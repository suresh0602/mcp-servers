FROM ghcr.io/metorial/mcp-container--da-okazaki--mcp-neo4j-server--mcp-neo-4-j-server:latest as neo4j_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=neo4j_mcp /app /app/neo4j_server

WORKDIR /app

ENV NEO4J_USERNAME=""
ENV NEO4J_PASSWORD=""
ENV NEO4J_URI=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "node", "/app/neo4j_server/build/index.js"]
