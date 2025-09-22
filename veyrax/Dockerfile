FROM ghcr.io/metorial/mcp-container--veyrax--veyrax-mcp--veyrax-mcp:latest as veyrax_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip
RUN pip install mcp-proxy --break-system-packages

COPY --from=veyrax_mcp /app /app/veyrax_server

WORKDIR /app/veyrax_server

ENV VEYRAX_API_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--host", "0.0.0.0", \
            "--pass-environment", \
            "--", \
            "npm","run", "start"]