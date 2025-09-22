FROM ghcr.io/metorial/mcp-container--geli2001--shopify-mcp--shopify-mcp:latest as shopify_mcp
WORKDIR /app


FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --no-cache-dir --break-system-packages

COPY --from=shopify_mcp /app /app/shopify_server

WORKDIR /app/shopify_server

ENV SHOPIFY_API_KEY=""
ENV MYSHOPIFY_DOMAIN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "./dist/index.js"]
