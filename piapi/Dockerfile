FROM ghcr.io/metorial/mcp-container--apinetwork--piapi-mcp-server--piapi-mcp-server:latest AS piapi_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=piapi_mcp /app /app/piapi_server

WORKDIR /app

ENV PIAPI_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/piapi_server/dist/index.js"]
