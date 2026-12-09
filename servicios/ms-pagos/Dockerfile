# ms-pagos · imagen multietapa (Proyecto final, F1)
# Construir:  docker build -t mercadoandino/ms-pagos:1.0.0 .

# Etapa 1: dependencias con uv. Se descarta al terminar (no llega a la imagen final).
FROM ghcr.io/astral-sh/uv:0.9-python3.13-bookworm-slim AS build
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
WORKDIR /app
# Primero solo el manifiesto: esta capa se reutiliza mientras no cambien las dependencias.
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project
# El código cambia a diario: va DESPUÉS, para no invalidar la capa de dependencias.
COPY app ./app
RUN uv sync --frozen --no-dev

# Etapa 2: lo mínimo para ejecutar, con un usuario propio (UID 10001, nunca root).
FROM python:3.13-slim AS runtime
ARG VERSION=1.0.0
LABEL org.opencontainers.image.title="ms-pagos" org.opencontainers.image.version="${VERSION}"
RUN groupadd -g 10001 andino \
 && useradd -u 10001 -g andino -m -s /usr/sbin/nologin andino \
 && mkdir -p /app/data && chown andino:andino /app/data
WORKDIR /app
COPY --from=build --chown=andino:andino /app /app
ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    PUERTO_SERVICIO=8004
USER 10001
# EXPOSE solo documenta: el puerto real sale de PUERTO_SERVICIO.
EXPOSE 8004
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import os, urllib.request as r; r.urlopen('http://127.0.0.1:' + os.environ.get('PUERTO_SERVICIO', '8004') + '/health/live', timeout=2)"]
# Forma exec: python es el PID 1 y recibe SIGTERM directamente; uvicorn hace el
# apagado elegante (PAGOS_APAGADO_SEGUNDOS) antes de que Kubernetes lo mate.
CMD ["python", "-m", "app"]
