FROM ghcr.io/metorial/mcp-container--dogukanakkaya--pulumi-mcp-server--pulumi-mcp-server:latest as pulumi_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=pulumi_mcp /app /app/pulumi_server

WORKDIR /app/pulumi_server

ENV PULUMI_ACCESS_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/pulumi_server/build/index.js"]