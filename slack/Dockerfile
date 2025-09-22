FROM ghcr.io/metorial/mcp-container--modelcontextprotocol--servers--slack:latest as slack_mcp
WORKDIR /app


FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --no-cache-dir --break-system-packages

COPY --from=slack_mcp /app /app/slack_server

WORKDIR /app/slack_server/src/slack

ENV SLACK_BOT_TOKEN=""
ENV SLACK_TEAM_ID=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "./dist/index.js"]
