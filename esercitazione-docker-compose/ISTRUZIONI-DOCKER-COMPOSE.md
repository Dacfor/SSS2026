# Esercitazione Docker Compose

Aprire il terminale nella cartella del progetto, dove si trova `docker-compose.yaml`.

### Build delle immagini

```
docker build -t banking-frontend:v1 -f frontend\Dockerfile .
docker build -t banking-backend:v1 -f backend\Dockerfile .
docker build -t banking-proxy:v1 -f reverse_proxy\Dockerfile reverse_proxy
```

### Avvio

```
docker compose up -d
docker compose ps
```

Il frontend è disponibile su [http://localhost](http://localhost). La documentazione FastAPI si trova su [http://localhost/api/docs](http://localhost/api/docs).

Il proxy riceve le richieste sulla porta 80 e le inoltra al frontend o al backend. Nel Dockerfile frontend e in `nginx.conf` ho lasciato commentate due righe aggiuntive: servono per far funzionare le chiamate API dal browser e caricare lo schema in Swagger.

### Comandi utili

Per vedere i log di tutti i servizi:

```
docker compose logs
```

Per seguire i log mentre l'applicazione è in esecuzione:

```
docker compose logs -f
```

Premere `Ctrl+C` per uscire dalla visualizzazione dei log.

Se modifichi e ricostruisci il frontend, ricrea il container per caricare la nuova immagine:

```
docker build -t banking-frontend:v1 -f frontend\Dockerfile .
docker compose up -d --force-recreate frontend
```

### Fermare i container

```
docker compose down
```
