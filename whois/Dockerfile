FROM ghcr.io/metorial/mcp-container--bharathvaj-ganesan--whois-mcp--whois-mcp:latest as whois_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=whois_mcp /app /app/whois_server

WORKDIR /app/whois_server

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/whois_server/dist/index.js"]
