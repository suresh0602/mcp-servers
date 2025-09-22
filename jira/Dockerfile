FROM ghcr.io/metorial/mcp-container--nguyenvanduocit--jira-mcp--jira-mcp:latest as jira_mcp

FROM python:3.13-slim as final
WORKDIR /app/jira_server

COPY --from=jira_mcp /app /app/jira_server

RUN pip install mcp-proxy --break-system-packages

ENV ATLASSIAN_HOST=""
ENV ATLASSIAN_EMAIL=""
ENV ATLASSIAN_TOKEN=""

EXPOSE 8080

ENTRYPOINT ["mcp-proxy",\
            "--port", "8080",\
            "--transport", "streamablehttp",\
            "--host", "0.0.0.0",\
            "--pass-environment",\
            "--",\
            "./out"]
