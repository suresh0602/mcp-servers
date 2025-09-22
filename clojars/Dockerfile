FROM ghcr.io/metorial/mcp-container--bigsy--clojars-mcp-server--clojars-mcp-server:latest as clojars_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=clojars_mcp /app /app/clojars_server

WORKDIR /app

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/clojars_server/build/index.js"]
