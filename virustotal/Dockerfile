FROM ghcr.io/metorial/mcp-container--burtthecoder--mcp-virustotal--mcp-virustotal:latest as virustotal_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=virustotal_mcp /app /app/virustotal_server

WORKDIR /app/virustotal_server

ENV VIRUSTOTAL_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--debug", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "npm", "run", "start"]
