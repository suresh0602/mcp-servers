FROM ghcr.io/metorial/mcp-container--chargebee--agentkit--modelcontextprotocol:latest as chargebee_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=chargebee_mcp /app /app

WORKDIR /app

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080",\ 
            "--transport", "streamablehttp",\
            "--host", "0.0.0.0",\ 
            "--",\ 
            "node", "dist/index.js"]