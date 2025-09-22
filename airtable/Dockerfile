FROM ghcr.io/metorial/mcp-container--felores--airtable-mcp--airtable-mcp:latest as airtable_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=airtable_mcp /app /app/airtable_server

WORKDIR /app

ENV AIRTABLE_API_KEY=""
EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/airtable_server/build/index.js"]