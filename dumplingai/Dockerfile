FROM ghcr.io/metorial/mcp-container--dumpling-ai--mcp-server-dumplingai--mcp-server-dumplingai:latest as dumplingai_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=dumplingai_mcp /app /app/dumplingai_server

WORKDIR /app

ENV DUMPLINGAI_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/dumplingai_server/build/index.js"]
