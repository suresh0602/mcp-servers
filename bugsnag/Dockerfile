FROM ghcr.io/metorial/mcp-container--tgeselle--bugsnag-mcp--bugsnag-mcp:latest as bugsnag_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=bugsnag_mcp /app /app/bugsnag_server

WORKDIR /app

ENV BUGSNAG_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
             "node", "/app/bugsnag_server/build/index.js"]
