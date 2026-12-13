# Browse PoC overlay (edge-lab only, NOT a release build).
# Starts from the image currently pinned in edge-lab and swaps in only what the
# tag-browse PoC changes: the south service binary and core REST files from the
# RobRaesemann/fledge feature/browse-poc core image, plus the s2opcua plugin
# from RobRaesemann/fledge-south-s2opcua feature/browse-poc (package run .deb).
# Why an overlay: build-fledge-image.yml currently fails because some plugin
# repos' latest .deb artifacts have expired, and a full rebuild would also pull
# in unrelated plugin changes.
ARG BASE_IMAGE=ghcr.io/robraesemann/fledge-with-plugins@sha256:f0b037e216b992a8d9e38691570827bd80163448ac170c597666024481e6a128
ARG CORE_IMAGE=ghcr.io/robraesemann/fledge:sha-f9cf5a8
FROM ${CORE_IMAGE} AS core
FROM ${BASE_IMAGE}
COPY --from=core /usr/local/fledge/services/fledge.services.south /usr/local/fledge/services/fledge.services.south
COPY --from=core /usr/local/fledge/python/fledge/services/core/api/south_browse.py /usr/local/fledge/python/fledge/services/core/api/south_browse.py
COPY --from=core /usr/local/fledge/python/fledge/services/core/routes.py /usr/local/fledge/python/fledge/services/core/routes.py
COPY s2opcua/ /usr/local/fledge/plugins/south/s2opcua/
LABEL org.opencontainers.image.description="Fledge with plugins + south tag-browse PoC (edge-lab only)"
