FROM ghcr.io/metorial/mcp-container--delano--postman-mcp-server--postman-mcp-server:latest AS postman_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=postman_mcp /app /app/postman_server

WORKDIR /app

ENV POSTMAN_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/postman_server/build/index.js"]
