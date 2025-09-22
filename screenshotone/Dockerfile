FROM ghcr.io/metorial/mcp-container--screenshotone--mcp--mcp:latest AS screenshotone_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=screenshotone_mcp /app /app/screenshotone_server

WORKDIR /app

ENV SCREENSHOTONE_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/screenshotone_server/build/index.js"]
