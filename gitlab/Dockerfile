FROM ghcr.io/metorial/mcp-container--modelcontextprotocol--servers--gitlab:latest as gitlab_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=gitlab_mcp /app /app/gitlab_server

WORKDIR /app/gitlab_server

ENV GITLAB_PERSONAL_ACCESS_TOKEN=""
ENV GITLAB_API_URL=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--debug", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "./src/gitlab/dist/index.js"]
