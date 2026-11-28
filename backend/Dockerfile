# Base images are pinned by tag and digest (Dependabot refreshes the digest weekly). The go
# directive in go.mod is the minimum Go patch: with GOTOOLCHAIN=local a stale builder fails the
# build instead of compiling against an older standard library.
# Stage 1: build a static binary
FROM golang:1.27-alpine@sha256:70bd7ddea8b6cbe5d6943cde279d6b67feb10cc924fb9100d1d8757c1575b280 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/server ./cmd/server

# Stage 2: minimal runtime (CA certificates included for SMTP/TLS, runs as non-root).
# The binary lives outside /app because docker-compose mounts the project there
# so the process can read its CONFIG_FILE.
FROM gcr.io/distroless/static-debian13:nonroot@sha256:8ce6dd87e9823c5b48dcfb2c8604714ccb351ce59607327bcc4957448da279b5
WORKDIR /app
COPY --from=build /out/server /server
EXPOSE 8081
USER nonroot:nonroot
ENTRYPOINT ["/server"]
