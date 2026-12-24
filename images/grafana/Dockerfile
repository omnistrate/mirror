# Grafana rebuilt with current Alpine packages. Upstream Grafana images ship
# zlib, OpenSSL and BusyBox packages whose Critical and High CVEs are already
# fixed in Alpine. Published as ghcr.io/omnistrate/grafana:<version>-patch<N>
# by build-patched-images.yml; bump N to pick up newer Alpine packages.
FROM docker.io/grafana/grafana:12.4.18@sha256:89a5cff883122647a8e6bedd628d747264cc657c0bdedc04e9e281388bff8dcc

USER root
RUN apk upgrade --no-cache
USER 472
