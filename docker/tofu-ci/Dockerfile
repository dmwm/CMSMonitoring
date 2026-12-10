FROM registry.cern.ch/vault/vault-grid-ca:1.0.0

ARG TOFU_VERSION=1.12.9

USER root

RUN set -eu; \
    apk add --no-cache \
        bash \
        git \
        jq \
        ca-certificates \
        gitlab-runner=19.6.2-r0; \
    apk add --no-cache --virtual .fetch curl unzip; \
    tmp="$(mktemp -d)"; \
    base="https://github.com/opentofu/opentofu/releases/download/v${TOFU_VERSION}"; \
    zip="tofu_${TOFU_VERSION}_linux_amd64.zip"; \
    curl -fsSL -o "${tmp}/${zip}" "${base}/${zip}"; \
    curl -fsSL -o "${tmp}/SHA256SUMS" "${base}/tofu_${TOFU_VERSION}_SHA256SUMS"; \
    (cd "${tmp}" && grep " ${zip}\$" SHA256SUMS | sha256sum -c -); \
    unzip -q -o "${tmp}/${zip}" -d "${tmp}"; \
    install -m 0755 "${tmp}/tofu" /usr/local/bin/tofu; \
    rm -rf "${tmp}"; \
    apk del .fetch; \
    got="$(tofu version | awk 'NR==1 { print $2 }' | tr -d v)"; \
    test "${got}" = "${TOFU_VERSION}"; \
    gitlab-runner --version

ENV TOFU_VERSION=${TOFU_VERSION}
