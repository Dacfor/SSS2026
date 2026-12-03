FROM node:20-alpine AS build
RUN apk add --no-cache git
RUN git clone --depth 1 https://github.com/mmenapace/SomeBankingApp /src
# Scarico il codice dell'applicazione nella cartella /src

WORKDIR /src/frontend
# Lavoro nella cartella del frontend

# Adattamento facoltativo: usa /api per inviare le richieste al backend tramite Nginx.
# Se attivato, togliere il commento alla riga seguente.
# RUN sed -i "s|http://127.0.0.1:8000|/api|" src/app/core/services/bank.services.ts

RUN npm ci
RUN ./node_modules/.bin/ng build

FROM nginx:alpine
COPY --from=build /src/frontend/dist/*/browser /usr/share/nginx/html/