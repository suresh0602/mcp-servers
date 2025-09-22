FROM ghcr.io/metorial/mcp-container--descope-sample-apps--descope-mcp-server--descope-mcp-server:latest as descope_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=descope_mcp /app /app/descope_server

WORKDIR /app

ENV DESCOPE_PROJECT_ID=""
ENV DESCOPE_MANAGEMENT_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/descope_server/build/index.js"]
