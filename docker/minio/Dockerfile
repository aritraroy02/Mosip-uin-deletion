# MinIO server + mc client, built from MinIO's own open-source code.
#
# MinIO stopped publishing free container images (minio/minio and minio/mc are
# gone from Docker Hub, and quay.io requires a login), so the local stack builds
# its own. One image carries both binaries: the server for docker-compose.yml,
# and mc for its healthcheck and for restore-minio.sh / verify.sh.
#
# Built automatically by `docker compose up` (see docker-compose.yml).
#
# MINIO_VERSION is pinned to a release on purpose: the current development
# snapshot (@latest) accepts bucket-notification subscriptions but never sends
# an event, which breaks the admin UI's live view (mc watch shows nothing).
# RELEASE.2025-10-15T17-29-55Z was tested and delivers them. Override with
#   docker compose build --build-arg MINIO_VERSION=<tag or commit> minio

ARG GO_IMAGE=golang:1-alpine

FROM ${GO_IMAGE} AS build
ARG MINIO_VERSION=RELEASE.2025-10-15T17-29-55Z
ARG MC_VERSION=latest
RUN apk add --no-cache git
ENV CGO_ENABLED=0 GOBIN=/out
RUN go install github.com/minio/minio@${MINIO_VERSION} \
 && go install github.com/minio/mc@${MC_VERSION}

FROM alpine:3
RUN apk add --no-cache ca-certificates
COPY --from=build /out/minio /out/mc /usr/bin/
EXPOSE 9000 9011
VOLUME ["/data"]
ENTRYPOINT ["minio"]
CMD ["server", "/data"]
