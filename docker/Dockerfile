# OpenClaw + MCP-сервер лесоруба (Python) в одном образе — для always-on лесоруба
# из модуля 18. Базовый образ на Node без pip/venv, поэтому доставляем Python-
# окружение и запекаем в него MCP-сервер (fastmcp + requests).
#
# Собирать из КОРНЯ репо (чтобы в контекст попал mcp-server/):
#   docker build -f docker/Dockerfile -t openclaw-woodcutter:local .
FROM ghcr.io/openclaw/openclaw:latest

USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends python3-venv python3-pip \
 && rm -rf /var/lib/apt/lists/*

# MCP-сервер лесоруба + изолированный venv с его зависимостями.
COPY mcp-server/ /opt/cognopolis-mcp/
RUN python3 -m venv /opt/cognopolis-mcp/.venv \
 && /opt/cognopolis-mcp/.venv/bin/pip install --no-cache-dir --upgrade pip \
 && /opt/cognopolis-mcp/.venv/bin/pip install --no-cache-dir -r /opt/cognopolis-mcp/requirements.txt \
 && chown -R node:node /opt/cognopolis-mcp

USER node
# Точка входа базового образа уже запускает gateway (node openclaw.mjs gateway) под tini.
