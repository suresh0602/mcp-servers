FROM bytebase/dbhub:latest AS dbhub_mcp

FROM node:lts-alpine AS final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --break-system-packages

COPY --from=dbhub_mcp /app /app

WORKDIR /app/

ENV DSN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--host", "0.0.0.0", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--pass-environment", \
            "--", \
            "node","/app/dist/index.js"]


