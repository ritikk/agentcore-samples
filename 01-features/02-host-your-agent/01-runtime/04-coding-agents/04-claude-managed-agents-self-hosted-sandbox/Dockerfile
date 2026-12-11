# Debian 12 (bookworm) with Python 3.13 from the official python image.
FROM public.ecr.aws/docker/library/python:3.13-slim-bookworm

ARG ANT_VERSION=1.9.0
ARG TARGETOS=linux
ARG TARGETARCH=arm64

RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates curl git \
 && rm -rf /var/lib/apt/lists/*

ADD https://github.com/anthropics/anthropic-cli/releases/download/v${ANT_VERSION}/ant_${ANT_VERSION}_${TARGETOS}_${TARGETARCH}.tar.gz /tmp/ant.tgz
RUN tar -xzf /tmp/ant.tgz -C /usr/local/bin ant \
 && chmod +x /usr/local/bin/ant && rm /tmp/ant.tgz

RUN useradd -m -d /home/agent -u 1000 agent
WORKDIR /workspace
RUN chown -R agent:agent /workspace

COPY --chown=agent:agent requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir -r /app/requirements.txt

COPY --chown=agent:agent server.py /app/server.py

USER agent
ENV HOME=/home/agent
EXPOSE 8080
CMD ["python3", "/app/server.py"]
