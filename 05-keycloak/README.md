# Avvio e test

1. Crea `.env` da `.env.example` e imposta una password locale.
2. Dalla cartella del progetto: `docker compose up --build -d`
3. Controlla i container: `docker compose ps`
4. Apri <http://localhost:4200> e accedi con un utente del realm `banking`.
5. Admin Keycloak: <http://localhost:8080/admin> · API: <http://localhost:8000/docs>
6. Log: `docker compose logs --tail 100` · Arresto: `docker compose down`

Non condividere `.env`; il file è escluso da Git e dal contesto Docker.
Il backend usa `extra_hosts` per raggiungere Keycloak all'indirizzo
`localhost:8080` tramite l'host Docker.
