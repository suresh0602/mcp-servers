FROM ghcr.io/metorial/mcp-container--github--github-mcp-server--github-mcp-server:latest as github_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=github_mcp /app /app/github_server
WORKDIR /app/github_server

ENV GITHUB_PERSONAL_ACCESS_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy",\
            "--debug",\
            "--port", "8080",\
            "--transport", "streamablehttp",\
            "--host", "0.0.0.0",\
            "--pass-environment",\
            "--",\
            "./out","stdio"]
