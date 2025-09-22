FROM ghcr.io/metorial/mcp-container--kenjihikmatullah--productboard-mcp--productboard-mcp as productboard_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=productboard_mcp /app /app/productboard_server

WORKDIR /app

ENV PRODUCTBOARD_ACCESS_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/productboard_server/build/index.js"]
