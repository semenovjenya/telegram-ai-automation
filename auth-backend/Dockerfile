FROM python:3.15.3-alpine3.24@sha256:8dd93c7c85ffa0a934cdbc771f47a0ed90866abb0a0a06ecc3a158764db1d9f1

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

RUN addgroup -S app && adduser -S -D -H -u 10001 -G app app

COPY requirements.lock ./requirements.lock
RUN python -m pip install --require-hashes --requirement requirements.lock \
    && python -m pip uninstall --yes setuptools wheel \
    && rm -rf /usr/local/lib/python3.11/site-packages/pip* /usr/local/bin/pip*

COPY --chown=app:app . .

USER app

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=3)"

CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
