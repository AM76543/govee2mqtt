ARG BUILD_FROM

# Build govee2mqtt from source (this fork) instead of copying
# the prebuilt upstream binary from ghcr.io/wez/govee2mqtt.
FROM rust:1-bookworm AS builder
ARG GOVEE_REPO=https://github.com/AM76543/govee2mqtt.git
ARG GOVEE_REF=main
# Supervisor passes BUILD_VERSION; using it here busts the Docker cache
# so each add-on version bump re-clones and rebuilds the fork.
ARG BUILD_VERSION
WORKDIR /src
RUN echo "building ${BUILD_VERSION}" && git clone --depth 1 --branch "${GOVEE_REF}" "${GOVEE_REPO}" . \
 && cargo build --release \
 && cp target/release/govee /govee

FROM $BUILD_FROM
COPY run.sh /run.sh
COPY --from=builder /govee /app/govee
COPY --from=builder /src/assets /app/assets/
COPY --from=builder /src/AmazonRootCA1.pem /app/
CMD [ "/run.sh" ]
