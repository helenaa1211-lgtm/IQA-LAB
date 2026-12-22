# Robô de coleta da estação MS800A (LQA/PUC-Rio) — imagem para o Cron Job do Render
FROM python:3.12-slim

# Horário de Brasília dentro do contêiner e logs aparecendo na hora
ENV TZ=America/Sao_Paulo \
    PYTHONUNBUFFERED=1 \
    CHROME_BIN=/usr/bin/chromium \
    CHROMEDRIVER_PATH=/usr/bin/chromedriver

# Chromium + chromedriver da mesma versão (vêm juntos do Debian) e bibliotecas do OCR
RUN apt-get update && apt-get install -y --no-install-recommends \
        chromium chromium-driver tzdata libgl1 libglib2.0-0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY robo_render.py .

# Uma coleta por execução; o Render agenda de hora em hora
CMD ["python", "robo_render.py"]
