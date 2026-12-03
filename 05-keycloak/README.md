# 05 — Keycloak

La stessa architettura del lab 04, ma con l'autenticazione OAuth/OIDC gestita da Keycloak: il realm `banking` viene importato all'avvio da `keycloak/banking-realm.json`.

## Avvio e test

1. Crea `.env` partendo da `.env.example` e imposta una password locale.
2. Dalla cartella del progetto: `docker compose up --build -d`
3. Controlla i container: `docker compose ps`
4. Apri http://localhost:4200 e accedi con un utente del realm `banking`.
5. Admin di Keycloak: http://localhost:8080/admin · API: http://localhost:8000/docs
6. Log: `docker compose logs --tail 100` · Arresto: `docker compose down`

## Note

- Non condividere `.env`: è escluso da git (`.gitignore`) e dal contesto Docker (`.dockerignore`).
- Il backend valida i token usando Keycloak a `localhost:8080`: dentro la rete di compose `localhost` non è la macchina host, per questo il compose usa `extra_hosts` con `host-gateway`.
