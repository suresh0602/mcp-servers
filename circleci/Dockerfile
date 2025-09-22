FROM ghcr.io/metorial/mcp-container--circleci-public--mcp-server-circleci--mcp-server-circleci:latest as circleci_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=circleci_mcp /app /app/circleci_server

WORKDIR /app

ENV CIRCLECI_TOKEN=""
ENV CIRCLECI_BASE_URL=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/circleci_server/dist/index.js"]
