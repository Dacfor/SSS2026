FROM node:20-alpine AS build
RUN apk add --no-cache git
RUN git clone --depth 1 --branch develop --single-branch https://github.com/mmenapace/SomeBankingApp.git /src \
    && git -C /src switch develop

WORKDIR /src/frontend

RUN npm ci
RUN ./node_modules/.bin/ng build

FROM nginx:alpine
COPY --from=build /src/frontend/dist/*/browser /usr/share/nginx/html/