# Base image pinned by digest. Tag 3.13-slim is mutable; the digest below
# is python:3.13.18-slim (trixie) as verified for linux/arm64. Update deliberately.
FROM --platform=linux/arm64 public.ecr.aws/docker/library/python@sha256:23b1477718ab33f0a4ce93553ba085a09ac7ea65171c7f4af028a9aca223ab5d

# checkov:skip=CKV_DOCKER_2: Liveness/readiness probing is performed by the Bedrock
# AgentCore runtime, not the image. The slim base has no curl/wget, so an in-image
# HEALTHCHECK would add a dependency without being consumed by the platform.

WORKDIR /app

ENV PYTHONUNBUFFERED=1 \
    DOCKER_CONTAINER=1 \
    AWS_REGION=ap-southeast-2 \
    AWS_DEFAULT_REGION=ap-southeast-2

COPY pyproject.toml pyproject.toml
# Upgrade pip first: the base image ships pip 25.0.1, which carries its own
# advisories and remains in the final image.
RUN pip install --no-cache-dir --upgrade pip && pip install --no-cache-dir .

ENV BUILD_VERSION=7

RUN useradd -m -u 1000 bedrock_agentcore
USER bedrock_agentcore

# The agent is served by BedrockAgentCoreApp().run(), which defaults to port 8080
# (the AgentCore Runtime HTTP contract port for /invocations and /ping).
EXPOSE 8080

COPY src/ .

CMD ["opentelemetry-instrument", "python", "-m", "assistant_agent"]
