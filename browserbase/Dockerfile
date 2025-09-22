FROM ghcr.io/metorial/mcp-container--browserbase--mcp-server-browserbase--browserbase:latest as browserbase_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=browserbase_mcp /app /app/browserbase_server

WORKDIR /app

ENV BROWSERBASE_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/browserbase_server/cli.js"]
