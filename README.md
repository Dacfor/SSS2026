# SSS2026 — Esercitazioni di Sviluppo Software

Repo con le esercitazioni del corso di Sviluppo Software (SSS2026), in ordine di svoluzione: dal primo lab su git fino ai microservizi con Docker Compose, Keycloak e Jenkins.

## Struttura

| Cartella | Argomento | Come avviarla |
|---|---|---|
| `01-lab-git/` | primo lab: repo, .gitignore, commit e push | — |
| `02-containerizzazione/` | primo Dockerfile, pagina statica su nginx | `docker build -t lab02 .` e `docker run -p 8080:80 lab02` |
| `03-docker-manuale/` | frontend e backend in due container separati, senza compose | vedi il README della cartella |
| `04-docker-compose/` | i tre servizi orchestrati con compose e reverse proxy | `docker compose up --build -d` |
| `05-keycloak/` | come il 04 ma con autenticazione Keycloak | vedi il README della cartella |
| `06-cloud/` | deploy su Azure (in preparazione) | — |

Ogni cartella ha un suo `README.md` con i comandi e le note del caso.

## Workflow

Provo a lavorare come visto a lezione: branch per le modifiche, PR verso `main` quando serve una review, messaggi di commit in stile Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
