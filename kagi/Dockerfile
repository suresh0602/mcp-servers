FROM ghcr.io/metorial/mcp-container--ac3xx--mcp-servers-kagi--mcp-servers-kagi:latest as kagi_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=kagi_mcp /app /app/kagi_server

WORKDIR /app

ENV KAGI_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/kagi_server/build/index.js"]
