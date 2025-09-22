FROM ghcr.io/metorial/mcp-container--apimatic--apimatic-validator-mcp--apimatic-validator-mcp:latest as apimatic_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=apimatic_mcp /app /app/apimatic_server

WORKDIR /app

ENV APIMATIC_API_KEY=""
EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
  "--port", "8080", \
  "--transport", "streamablehttp", \
  "--host", "0.0.0.0", \
  "--pass-environment", \
  "--", \
  "node", "/app/apimatic_server/build/index.js"]
