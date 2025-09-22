FROM ghcr.io/metorial/mcp-container--abhiz123--todoist-mcp-server--todoist-mcp-server:latest as todoist_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=todoist_mcp /app /app/todoist_server

WORKDIR /app

ENV TODOIST_API_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/todoist_server/dist/index.js"]
