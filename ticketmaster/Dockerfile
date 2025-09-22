FROM ghcr.io/metorial/mcp-container--delorenj--mcp-server-ticketmaster--mcp-server-ticketmaster:latest AS ticketmaster_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=ticketmaster_mcp /app /app/ticketmaster_server

WORKDIR /app

ENV TICKETMASTER_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/ticketmaster_server/build/index.js"]
