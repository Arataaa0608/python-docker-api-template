FROM python:3.12-slim

WORKDIR /app

# 依存を先に入れる（キャッシュ効く）
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt