FROM ghcr.io/metorial/mcp-container--yuna0x0--hackmd-mcp--hackmd-mcp:latest as hackmd_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=hackmd_mcp /app /app/hackmd_server

WORKDIR /app/hackmd_server

ENV HACKMD_API_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/hackmd_server/dist/index.js"]