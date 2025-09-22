FROM ghcr.io/metorial/mcp-container--tiberriver256--mcp-server-azure-devops--mcp-server-azure-devops:latest as azure_devops_mcp
WORKDIR /app

FROM node:lts-alpine as final

RUN apk add --no-cache python3 py3-pip 
RUN pip install mcp-proxy --break-system-packages

COPY --from=azure_devops_mcp /app /app/azure_devops_server

WORKDIR /app

ENV AZURE_DEVOPS_ORG_URL=""
ENV AZURE_DEVOPS_AUTH_METHOD=""
ENV AZURE_DEVOPS_PAT=""
ENV AZURE_DEVOPS_DEFAULT_PROJECT=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/azure_devops_server/dist/index.js"]
