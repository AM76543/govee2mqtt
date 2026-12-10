ARG BUILD_FROM

# Build govee2mqtt from source (this fork) instead of copying
# the prebuilt upstream binary from ghcr.io/wez/govee2mqtt.
FROM rust:1-bookworm AS builder
ARG GOVEE_REPO=https://github.com/AM76543/govee2mqtt.git
ARG GOVEE_REF=main
WORKDIR /src
RUN git clone --depth 1 --branch "${GOVEE_REF}" "${GOVEE_REPO}" . \
 && cargo build --release \
 && cp target/release/govee /govee

FROM $BUILD_FROM
COPY run.sh /run.sh
COPY --from=builder /govee /app/govee
COPY --from=builder /src/assets /app/assets/
COPY --from=builder /src/AmazonRootCA1.pem /app/
CMD [ "/run.sh" ]
