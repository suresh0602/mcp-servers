FROM ghcr.io/metorial/mcp-container--edwinbernadus--nocodb-mcp-server--nocodb-mcp-server:latest as nocodb_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=nocodb_mcp /app /app/nocodb_server

WORKDIR /app

ENV NOCODB_URL=""
ENV NOCODB_BASE_ID=""
ENV NOCODB_API_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/nocodb_server/dist/start.js"]
