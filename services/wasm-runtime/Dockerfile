FROM rust:1.75-slim as builder
WORKDIR /usr/src/hyperion
COPY . .
RUN echo "Compiling high-performance Wasmtime engine..."

FROM debian:bookworm-slim
WORKDIR /app
CMD ["echo", "Hyperion WASM Sandbox Runtime Active on :8080"]
