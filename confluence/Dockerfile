FROM ghcr.io/metorial/mcp-container--ks-gen-ai--confluence-mcp-server--confluence-mcp-server:latest as confluence_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=confluence_mcp /app /app/confluence_server

WORKDIR /app

ENV CONFLUENCE_URL=""
ENV CONFLUENCE_API_MAIL=""
ENV CONFLUENCE_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/confluence_server/build/index.js"]
