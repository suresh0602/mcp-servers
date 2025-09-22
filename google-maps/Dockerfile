FROM ghcr.io/metorial/mcp-container--modelcontextprotocol--servers--google-maps AS google_maps_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=google_maps_mcp /app /app/google_maps_server

WORKDIR /app/google_maps_server

ENV GOOGLE_MAPS_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "./src/google-maps/dist/index.js"]
