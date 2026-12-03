# MOSIP Collab Data Admin

A read-only browser for the restored MOSIP environment — the seven Postgres
databases *and* the MinIO object store. Every table, every column, every object
key, no SQL — plus search across all of it at once.

## Running

The Docker stack from [`../docker`](../docker) must be up first.

```bash
pip install -r requirements.txt
python server.py
```

Then open **http://127.0.0.1:8090**. Override with `ADMIN_PORT`, `PGHOST`,
`PGUSER`, `PGPASSWORD` if your setup differs from the compose defaults.

## What it does

**Browse.** The sidebar lists each database with a live/offline dot, its table
count and on-disk size. Expand one to see every table with its row count; click
a table to page through it. Column headers sort, and the header shows each
column's Postgres type.

**Search in a table.** The box above the grid filters rows as you type and
reports an exact match count.

**Search everything.** The top-bar box sweeps every table in every database and
returns the tables containing the term, ranked by match count. Click a result to
jump straight into that table with the filter already applied — useful for
tracing one identifier (a RID, a UIN hash, a `token_id`) across module
boundaries.

**Search modes.** *Exact* matches a whole column value and can use the existing
btree indexes. *Contains* finds a substring anywhere and must read every row.
*Auto* (the default) picks Exact when the term looks like a complete identifier
— no spaces, no wildcards — and Contains otherwise. The mode actually used is
always stated under the results.

**Browse the object store.** The sidebar's *MinIO object store* group lists all
eight buckets with object counts and sizes. Open one to page through its keys
with size and last-modified, filter keys as you type, and click any key to see
its metadata plus a preview — decoded as text or JSON where it is text, as hex
where it is binary.

**Inspect big values.** Cells longer than 300 characters are clipped with a
`…more` link; binary columns render as `<n> bytes: <hex>`. Clicking either opens
the full value (32 KB of hex for binary).

**Live changes.** Every change shows up in the open browser within
milliseconds, with no refresh or polling. When a deletion runs, the open table
or bucket re-renders, the changed tables' sidebar counts switch to exact
figures and flash, and the *Live changes* panel lists each table and bucket
touched, with a millisecond timestamp. The **live** badge in the top bar shows
whether every database and bucket is connected. Measured end to end, from a
committed change to the browser, it takes 9–30 ms for Postgres and 10–21 ms for
MinIO.

## Why it is built this way

**Browsing never writes.** Every browsing connection sets
`default_transaction_read_only` and a statement timeout, so a stray query can
neither modify data nor pin a connection open.

**Live changes are pushed, not polled.** Polling cannot meet "within
milliseconds" without hammering 2 M-row tables, and Postgres's own statistics
lag by up to 10 s. Instead:

- *Postgres:* on start, the server installs a statement-level trigger
  (`admin_live_notify`) on every table, which calls `pg_notify`. One
  `LISTEN` connection per database relays the notifications. That is one
  message per SQL statement, not per row, so a bulk delete costs one message.
  The installer re-runs every 30 s, so it covers tables that a restore or a
  service creates later.
- *MinIO:* one `ListenBucketNotification` stream per bucket. Each event patches
  the in-memory key index, so counts stay exact without re-listing 39k keys.
- *Browser:* both feed one Server-Sent Events stream, `/api/events`. Bursts are
  coalesced over 40 ms, so a deletion re-renders each view once.

The triggers are the only thing this tool writes. They live in their own
schema, `admin_live`. `python server.py --remove-live` drops that schema, and
with it every trigger. `ADMIN_LIVE=0` turns the feed off and leaves the
databases untouched.

MinIO's current development source accepts notification subscriptions but
never sends an event, so `docker/minio/Dockerfile` pins a release that does
(`RELEASE.2025-10-15T17-29-55Z`).

**Binary columns are never selected raw.** `ida.identity_cache` carries roughly
1.5 MB of biometric `bytea` per row; a 50-row page would otherwise be ~75 MB.
The size-plus-hex summary is computed in Postgres, so the bytes never cross the
wire.

**Search casts the row, not each column.** `ROW(a, b, c)::text ILIKE …` costs
one comparison per row instead of one per column. On
`resident_transaction` (36 columns) the per-column form took 15.3 s and blew
past the timeout; the row form takes about 3 s.

**Deep search is opt-in.** By default the sweep skips columns with no length
limit. In `resident_transaction` the two unbounded JWS signature columns are 72%
of the row text, and nobody substring-searches a cryptographic signature.
Ticking **deep** puts them back when you really do want every byte covered —
about 3× slower. Whichever columns were skipped are named under the table title,
so the coverage is never silent.

**Object keys are indexed in memory.** packet-manager alone holds 39,336 keys;
re-listing it over S3 for every page or keystroke would make the UI unusable.
The whole estate is ~49k keys, so the full index is built once (about 33 s) and
then filtering and paging are instant — a cached overview returns in 0.45 s.
Because the index is in memory, the object store is swept on every global
search at no meaningful cost, whatever the mode.

**Sweeps run concurrently**, across databases and across tables within each one.
The six 2.1 M-row Spring Batch tables in `mosip_credential` would otherwise
dominate every global search. This took one trace from 69 s to under 15 s.

**Exact match is the biggest lever by far.** MOSIP already indexes the
identifier columns people trace, so `column = value` is a bitmap index scan
while `ILIKE '%…%'` can use no index and must read every row. Measured on
`resident_transaction`, same single matching row: **10,299 ms versus 81 ms —
127x**. A whole-estate sweep for a UUID that previously left ten large tables
unsearched now covers every table in about 10 s.

## Limits worth knowing

In **Contains** mode a search genuinely has to read every byte of every table,
so on this dataset it stays a tens-of-seconds operation and the 2.1 M-row batch
tables will usually exceed the per-table ceiling. Those are reported as not
searched rather than silently dropped — open such a table and search it
directly, which uses the longer browsing timeout, or switch to Exact. Everything
is slower while a restore is running and competing for the disk.

Row counts in the sidebar are planner estimates (instant); the exact count is
computed for the table actually open.

The object index is built when the server first reads a bucket. After that,
the live feed keeps it current. **Refresh** rebuilds it from scratch, for
example if the feed was offline while something wrote to MinIO.

The live triggers fire on every statement, including ones that change no rows,
so a `DELETE … WHERE false` still appears in the feed. If a restore re-creates
a table, that table has no trigger until the next 30 s re-scan.
