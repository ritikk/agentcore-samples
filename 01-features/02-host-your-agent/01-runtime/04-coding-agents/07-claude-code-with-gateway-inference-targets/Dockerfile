# AgentCore Runtime requires linux/arm64; deploy.py passes the right --platform flag.
FROM node:22-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git curl \
    && rm -rf /var/lib/apt/lists/*

# Python 3.13 (uv-managed standalone build) in a venv that is first on PATH, so
# `python3`/`pip` resolve to 3.13 rather than the distro interpreter.
COPY --from=ghcr.io/astral-sh/uv:0.13.14 /uv /usr/local/bin/uv
ENV UV_PYTHON_INSTALL_DIR=/opt/python
RUN uv python install 3.13 \
    && uv venv --seed --python 3.13 /opt/venv \
    && chmod -R a+rX /opt/python /opt/venv
ENV PATH="/opt/venv/bin:${PATH}"

# boto3 is only used to fetch the gateway token from AgentCore Identity, with the
# runtime's workload identity. The image itself contains no credentials.
RUN pip install --no-cache-dir boto3==1.42.5

RUN npm install -g @anthropic-ai/claude-code@2.1.140

# The gateway credential is injected per invocation as ANTHROPIC_AUTH_TOKEN;
# settings.json carries only non-secret configuration.
RUN mkdir -p /opt/claude-config /mnt/workspace
COPY settings.json /opt/claude-config/settings.json
COPY agent_server.py /opt/agent_server.py

ENV HOME=/root \
    AGENT_WORKSPACE=/mnt/workspace \
    PYTHONUNBUFFERED=1

EXPOSE 8080
CMD ["python3", "/opt/agent_server.py"]
