FROM mcp/stripe:latest AS stripe_mcp
WORKDIR /app

FROM node:lts-alpine as final
RUN apk add --no-cache python3 py3-pip pnpm
RUN pip install mcp-proxy --no-cache-dir --break-system-packages

COPY --from=stripe_mcp /app /app/stripe_server

WORKDIR /app/stripe_server/src/stripe

ENV STRIPE_SECRET_KEY=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy", \
            "--host", "0.0.0.0", \
            "--port", "8080", \
            "--transport", "streamablehttp", \
            "--pass-environment", \
            "--", \
            "node", "/app/stripe_server/dist/index.js", \
            "--tools=all"]

