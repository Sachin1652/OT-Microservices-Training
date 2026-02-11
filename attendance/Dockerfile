FROM alpine:latest
MAINTAINER sachin
WORKDIR /app
RUN apk add --no-cache ca-certificates curl
COPY attendance /app/
COPY config.yaml /app/config.yaml
ENV CONFIG_FILE=/app/config.yaml
EXPOSE 8081
ENTRYPOINT ["./attendance"]
