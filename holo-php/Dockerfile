# syntax=docker/dockerfile:1
# Ultra-slim PHP 8.6 CLI + Composer 2 + Holo v11 (holo-pm) OCI image with shared CAS volume support
FROM --platform=$BUILDPLATFORM alpine:3.24 AS holo-fetch

ARG TARGETARCH
ARG HOLO_V11_MANIFEST_URL="https://raw.githubusercontent.com/awesome-os/holo-v11/main/index/holo-compiler-lockfile.json"

RUN set -eux; \
    case "${TARGETARCH:-amd64}" in \
      amd64) HOLO_ARCH="x86_64" ;; \
      arm64) HOLO_ARCH="aarch64" ;; \
      *) echo "Unsupported TARGETARCH: ${TARGETARCH:-unset}" >&2; exit 1 ;; \
    esac; \
    apk add --no-cache ca-certificates curl jq; \
    MANIFEST_JSON="$(curl -fsSL --retry 4 --retry-delay 3 --retry-all-errors "${HOLO_V11_MANIFEST_URL}")"; \
    ENTRY="$(printf '%s' "${MANIFEST_JSON}" | jq -er --arg f "holo-pm-linux-${HOLO_ARCH}" '[.dependencies[] | select(.filename == $f)][0]')"; \
    HOLO_URL="$(printf '%s' "${ENTRY}" | jq -r '.downloadUrl')"; \
    HOLO_SHA512="$(printf '%s' "${ENTRY}" | jq -r '.sha512')"; \
    curl -fsSL --retry 4 --retry-delay 3 --retry-all-errors "${HOLO_URL}" -o /tmp/holo-pm; \
    printf '%s  %s\n' "${HOLO_SHA512}" /tmp/holo-pm | sha512sum -c -; \
    chmod 0755 /tmp/holo-pm

FROM composer:2 AS composer-bin

FROM php:8.6-cli-alpine

LABEL org.opencontainers.image.title="Awesome-OS holo-php" \
      org.opencontainers.image.description="Slim PHP 8.6 CLI Alpine image with Composer 2 and Holo v11 holo-pm CAS runtime" \
      org.opencontainers.image.source="https://github.com/awesome-os/dockerimages" \
      org.opencontainers.image.licenses="MIT"

RUN apk add --no-cache ca-certificates && mkdir -p /var/lib/b8g/cas/v11/composer

COPY --from=composer-bin /usr/bin/composer /usr/local/bin/composer
COPY --from=holo-fetch /tmp/holo-pm /bin/holo-pm

ENV SSL_CERT_FILE="/etc/ssl/certs/ca-certificates.crt" \
    B8G_CAS_DIR="/var/lib/b8g/cas" \
    B8G_CAS_V11_ROOT="/var/lib/b8g/cas/v11" \
    COMPOSER_CACHE_DIR="/var/lib/b8g/cas/v11/composer"

VOLUME ["/var/lib/b8g/cas"]
