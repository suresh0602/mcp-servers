FROM ghcr.io/metorial/mcp-container--vrknetha--mcp-server-firecrawl--mcp-server-firecrawl:latest as firecrawl_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=firecrawl_mcp /app /app/firecrawl_server

WORKDIR /app/firecrawl_server

ENV FIRECRAWL_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "npm","run","start"]
