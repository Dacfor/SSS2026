# 03 — Docker senza compose

Stessa app bancaria vista a lezione, ma frontend e backend girano in due container separati, avviati a mano con `docker run`: niente compose, tutto esplicito.

## Struttura

- `frontend/` — Dockerfile che compila l'app Angular con node e la serve con nginx
- `backend/` — Dockerfile per l'API FastAPI

## Comandi

Build delle immagini (dalla cartella che contiene il Dockerfile):

```
docker build -t frontend .
docker build -t backend .
```

Avvio dei container:

```
docker run -d -p 4200:80 --name frontend-app frontend
docker run -d -p 8000:8000 --name backend-app backend
```

- il frontend risponde su http://localhost:4200
- la documentazione di FastAPI su http://localhost:8000/docs
