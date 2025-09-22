FROM ghcr.io/metorial/mcp-container--graphlit--graphlit-mcp-server--graphlit-mcp-server:latest as graphlit_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=graphlit_mcp /app /app/graphlit_server

WORKDIR /app/graphlit_server

ENV GRAPHLIT_ORGANIZATION_ID=""
ENV GRAPHLIT_ENVIRONMENT_ID=""
ENV GRAPHLIT_JWT_SECRET=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/graphlit_server/dist/index.js"]