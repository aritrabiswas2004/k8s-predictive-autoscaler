# Pinned by digest (multi-arch index); Dependabot proposes updates.
FROM python:3.15.3-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PYTHONPATH=/app/src

WORKDIR /app
# All dependencies ship wheels for linux/amd64 and linux/arm64, so no compiler is needed.
COPY requirements.txt .
RUN pip install --only-binary=:all: -r requirements.txt

COPY src/ src/

# Unprivileged user (same uid as distroless "nonroot").
USER 65532:65532
EXPOSE 8000
ENTRYPOINT ["python", "-m", "forecaster"]
