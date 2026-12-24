# ---------- Estágio de build ----------
FROM python:3.11-slim AS builder

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Instala as dependências em um virtualenv isolado, que será copiado inteiro
# para a imagem final (sem pip cache, sem arquivos de build)
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Dependências primeiro: esta camada fica em cache enquanto o requirements.txt não mudar
# (psycopg2-binary já traz o libpq, então não precisa de gcc nem libpq-dev;
# se trocar para psycopg2 "puro", instale gcc e libpq-dev APENAS neste estágio)
COPY requirements.txt .
RUN pip install -r requirements.txt

# ---------- Estágio final ----------
FROM python:3.11-slim

# Sem .pyc e com logs sem buffer (aparecem direto no docker logs)
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /app

# Apenas o virtualenv pronto e o código-fonte
COPY --from=builder /opt/venv /opt/venv
COPY app.py .

# Executa como usuário sem privilégios
RUN useradd --system --no-create-home --uid 10001 appuser
USER appuser

# Porta padrão do serviço (a app lê PORT; se vazio, usa 8002)
ENV PORT=8002
EXPOSE 8002

# DATABASE_URL e AUTH_SERVICE_URL são obrigatórias e devem ser injetadas em
# tempo de execução (env_file/environment no compose, Secret no Kubernetes).
# Não são embutidas na imagem.

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
    CMD ["python", "-c", "import os, urllib.request as u; u.urlopen('http://127.0.0.1:%s/health' % os.getenv('PORT', '8002'), timeout=3)"]

# Servidor WSGI de produção (em vez do app.run do Flask). Shell form via sh -c
# para expandir $PORT; o exec garante que o gunicorn receba os sinais do Docker.
CMD ["sh", "-c", "exec gunicorn --bind 0.0.0.0:${PORT} --workers 2 --access-logfile - app:app"]
