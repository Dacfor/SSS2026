FROM python:3.11-slim
WORKDIR /app

# prima le dipendenze, così questo layer viene riusato finché requirements non cambia
COPY ./requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# poi tutto il codice dell'applicazione (non solo main.py)
COPY . .

EXPOSE 8000

# comando di avvio fisso (come da slide 30)
ENTRYPOINT ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]