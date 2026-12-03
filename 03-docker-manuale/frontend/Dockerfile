# prima fase: costruisco l'app Angular con node
FROM node AS build
WORKDIR /app

# copio il progetto nella cartella di lavoro del container
COPY . .

# installo le dipendenze
RUN npm i

# compilo l'app con la cli di angular presa da node_modules
RUN ./node_modules/.bin/ng build

# seconda fase: runtime leggero, nginx serve i file compilati
FROM nginx:alpine
COPY --from=build /app/dist/SomeBankingFrontend/browser /usr/share/nginx/html

EXPOSE 80