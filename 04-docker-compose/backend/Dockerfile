FROM python:3.12-slim
#
RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*
    #installo git ma evito pacchetti inutili e pulisco cache
RUN git clone --depth 1 https://github.com/mmenapace/SomeBankingApp /src
#clono l'ultimo commit della repo e metto tutto nella cartella /src
WORKDIR /src/backend
#imposto la directory di lavoro
RUN pip install --no-cache-dir -r requirements.txt
RUN pip install --no-cache-dir fastapi

#installo dipendende requirements.txt 
EXPOSE 8000
# servizio ascolta sulla porta 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
#fa ascoltare uvicorn su tutte le interfacce