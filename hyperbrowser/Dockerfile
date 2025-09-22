FROM ghcr.io/metorial/mcp-container--hyperbrowserai--mcp--mcp:latest as hyperbrowser_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=hyperbrowser_mcp /app /app/hyperbrowser_server

WORKDIR /app/hyperbrowser_server

ENV HYPERBROWSER_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "npm", "run", "start"]