FROM ghcr.io/metorial/mcp-container--kaliaboi--mcp-zotero--mcp-zotero:latest as zotero_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=zotero_mcp /app /app/zotero_server

WORKDIR /app/zotero_server

ENV ZOTERO_API_KEY=""
ENV ZOTERO_USER_ID=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "--no-network-family-autoselection", \
            "/app/zotero_server/build/server.js"]