FROM ghcr.io/metorial/mcp-container--gotohuman--gotohuman-mcp-server--gotohuman-mcp-server:latest as gotohuman_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=gotohuman_mcp /app /app/gotohuman_server

WORKDIR /app/gotohuman_server

ENV GOTOHUMAN_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/gotohuman_server/build/index.js"]
