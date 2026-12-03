FROM python:3.12-slim

# git serve per clonare la repo dell'app; evito pacchetti inutili e pulisco la cache
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

# clono il branch develop della repo esterna
# TODO: pinnare un commit specifico per rendere la build riproducibile
RUN git clone --depth 1 --branch develop --single-branch https://github.com/mmenapace/SomeBankingApp.git /src \
    && git -C /src switch develop

WORKDIR /src/backend

RUN pip install --no-cache-dir -r requirements.txt

EXPOSE 8000

# uvicorn su tutte le interfacce, così il container è raggiungibile dagli altri
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]