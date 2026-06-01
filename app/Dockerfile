FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum* ./
RUN go mod download 2>/dev/null || true
COPY . .
RUN go mod tidy && CGO_ENABLED=0 GOOS=linux go build -o server .

FROM alpine:3.19
RUN apk add --no-cache ca-certificates wget
COPY --from=builder /app/server /server
ENV PORT=8080
EXPOSE 8080
USER nobody
ENTRYPOINT ["/server"]
