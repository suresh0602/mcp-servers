FROM ghcr.io/metorial/mcp-container--tavily-ai--tavily-mcp--tavily-mcp:latest as tavily_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=tavily_mcp /app /app/tavily_server

WORKDIR /app

ENV TAVILY_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port",\
             "8080",\
              "--transport",\
               "streamablehttp",\
             "--host", "0.0.0.0", \
             "--pass-environment", \
             "--", "node", \
             "/app/tavily_server/build/index.js"]
