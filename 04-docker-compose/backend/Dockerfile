FROM python:3.12-slim

# installo git (serve per clonare la repo dell'app),
# evitando pacchetti inutili e pulendo la cache di apt
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# clono l'ultimo commit della repo e lo metto in /src
# TODO: pinnare un commit specifico per rendere la build riproducibile
RUN git clone --depth 1 https://github.com/mmenapace/SomeBankingApp /src

WORKDIR /src/backend

# installo le dipendenze di requirements.txt senza riempire la cache
RUN pip install --no-cache-dir -r requirements.txt
RUN pip install --no-cache-dir fastapi

# il servizio ascolta su questa porta
EXPOSE 8000

# uvicorn su tutte le interfacce, così il container è raggiungibile dagli altri
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]