# -------- Build Stage --------
FROM golang:1.21-alpine AS builder

WORKDIR /app
RUN apk add --no-cache git

COPY go.mod go.sum ./
RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o attendance

# -------- Runtime Stage --------
FROM alpine:latest

LABEL maintainer="sachin"

WORKDIR /app

RUN apk add --no-cache ca-certificates curl

COPY --from=builder /app/attendance .
COPY config.yaml .

ENV CONFIG_FILE=/app/config.yaml

EXPOSE 8081

ENTRYPOINT ["./attendance"]
