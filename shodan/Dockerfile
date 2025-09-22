FROM ghcr.io/metorial/mcp-container--burtthecoder--mcp-shodan--mcp-shodan:latest AS shodan_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=shodan_mcp /app /app/shodan_server

WORKDIR /app

ENV SHODAN_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/shodan_server/build/index.js"]
