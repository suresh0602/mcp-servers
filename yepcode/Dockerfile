FROM ghcr.io/metorial/mcp-container--yepcode--mcp-server-js--mcp-server-js:latest as yepcode_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=yepcode_mcp /app /app/yepcode_server

WORKDIR /app/yepcode_server

ENV YEPCODE_API_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "npm","run","start"]
