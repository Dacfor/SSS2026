# 04 — Docker Compose

I tre servizi (frontend, backend, reverse proxy) orchestrati con compose: solo il proxy espone una porta verso l'esterno, gli altri due restano nella rete interna.

## Build delle immagini

Il compose usa le immagini già pronde (`banking-frontend:v1`, ecc.), quindi prima si costruiscono:

```
docker build -t banking-frontend:v1 -f frontend/Dockerfile .
docker build -t banking-backend:v1 -f backend/Dockerfile .
docker build -t banking-proxy:v1 -f reverse_proxy/Dockerfile reverse_proxy
```

## Avvio

```
docker compose up -d
docker compose ps
```

- frontend: http://localhost
- documentazione FastAPI: http://localhost/api/docs

Il proxy riceve tutto sulla porta 80 e smista: le pagine al frontend, le richieste `/api/` al backend. In `nginx.conf` ho lasciato due righe commentate: servono per far funzionare le chiamate API dal browser e caricare lo schema in Swagger.

## Comandi utili

```
docker compose logs -f     # log in tempo reale (Ctrl+C per uscire)
docker compose down        # fermare i container
```

Se ricostruisci il frontend dopo una modifica, ricrea il container per usare la nuova immagine:

```
docker build -t banking-frontend:v1 -f frontend/Dockerfile .
docker compose up -d --force-recreate frontend
```
