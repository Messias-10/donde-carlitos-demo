# syntax=docker/dockerfile:1
# API Donde Carlitos — build multi-stage. Sin secretos en la imagen: el .env
# se pasa en tiempo de ejecución (docker compose env_file).

# ---- build ----
FROM golang:1.27.4-alpine@sha256:0a5f7fe796599ff487605987432e7619ae45beeb2fba4c2ce0b907879932aebf AS build
WORKDIR /src
ENV CGO_ENABLED=0 GOOS=linux GOFLAGS=-trimpath

COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download && go mod verify

COPY . .
RUN --mount=type=cache,target=/go/pkg/mod --mount=type=cache,target=/root/.cache/go-build \
    go build -ldflags="-s -w -buildid=" -o /out/server ./cmd/server && \
    go build -ldflags="-s -w -buildid=" -o /out/setup-admin ./cmd/setup-admin && \
    mkdir -p /out/data /out/imagenes

# ---- runtime ----
# distroless static: sin shell ni gestor de paquetes. Usuario nonroot (65532).
FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5
WORKDIR /app
COPY --from=build /out/server /app/server
COPY --from=build /out/setup-admin /app/setup-admin
# /data pertenece a nonroot: un volumen con nombre nuevo hereda este dueño.
COPY --from=build --chown=65532:65532 /out/data /data
COPY --from=build --chown=65532:65532 /out/imagenes /imagenes

USER 65532:65532
ENV DB_PATH=/data/carlitos.db IMAGENES_DIR=/imagenes LISTEN_ADDR=:8080
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=4s --start-period=10s --retries=3 CMD ["/app/server", "-healthcheck"]
ENTRYPOINT ["/app/server"]
