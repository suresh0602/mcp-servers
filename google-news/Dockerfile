FROM ghcr.io/metorial/mcp-container--chanmeng666--server-google-news--server-google-news as google_news_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=google_news_mcp /app /app/google_news_server

WORKDIR /app/google_news_server

ENV SERP_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "npm","run","start"]
