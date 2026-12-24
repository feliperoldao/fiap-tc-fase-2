
# ---------- Estágio de build ----------
FROM golang:1.27-alpine AS builder
WORKDIR /app

# Copia apenas os arquivos de dependência para aproveitar o cache de camadas
COPY go.mod handlers.go key.go main.go ./
# (requer go.sum: gere com `go mod tidy`)
RUN go mod tidy
RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download && go mod verify


# Binário estático (sem CGO), compatível com a imagem distroless
RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /app/server .

# ---------- Estágio final ----------
FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app

COPY --from=builder /app/server /app/server

# Porta padrão do serviço (a app lê PORT; se vazio, usa 8001)
ENV PORT=8001
EXPOSE 8001

# DATABASE_URL e MASTER_KEY são obrigatórias e devem ser injetadas em tempo de
# execução (env_file/environment no compose, Secret no Kubernetes).
# Não são embutidas na imagem.

USER nonroot:nonroot
ENTRYPOINT ["/app/server"]
