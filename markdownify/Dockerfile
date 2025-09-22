FROM ghcr.io/metorial/mcp-container--zcaceres--mcp-markdownify-server--mcp-markdownify-server:latest as markdownify_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=markdownify_mcp /app /app/markdownify_server

WORKDIR /app/markdownify_server

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/markdownify_server/dist/index.js"]