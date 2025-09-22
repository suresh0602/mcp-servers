FROM ghcr.io/metorial/mcp-container--34892002--bilibili-mcp-js--bilibili-mcp-js:latest as bilibili_mcp
WORKDIR /app

FROM node:lts-alpine as final

RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=bilibili_mcp /app /app

WORKDIR /app

EXPOSE 8080

ENTRYPOINT ["mcp-proxy",\
             "--port", "8080", \
             "--transport", "streamablehttp",\
              "--host", "0.0.0.0",\
               "--", "node", "dist/index.js"]