FROM ghcr.io/metorial/mcp-container--yuna0x0--anilist-mcp--anilist-mcp:latest as anilist_mcp
WORKDIR /app

FROM node:lts-alpine as final

RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=anilist_mcp /app /app/anilist_server

WORKDIR /app

ENV ANILIST_TOKEN=""
EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/anilist_server/dist/index.js"]
