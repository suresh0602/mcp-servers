FROM ghcr.io/metorial/mcp-container--modelcontextprotocol--servers--memory:latest AS build_stage

FROM node:lts-alpine AS final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

WORKDIR /app

COPY --from=build_stage /app /app

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--host", "0.0.0.0", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--pass-environment", \
            "--", \
            "node", "/app/src/memory/dist/index.js"]

