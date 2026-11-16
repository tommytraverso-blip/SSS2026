# FASE 1: Costruiamo il sito Angular
FROM node:24-alpine AS build

WORKDIR /app

RUN apk add --no-cache git

RUN git clone https://github.com/mmenapace/SomeBankingApp.git

WORKDIR /app/SomeBankingApp/frontend

RUN sed -i 's|http://127.0.0.1:8000|/api|g' src/app/core/services/bank.services.ts

RUN npm ci

RUN npm run build

# FASE 2: Prepariamo il server che mostrerà il sito
FROM nginx:alpine

COPY --from=build /app/SomeBankingApp/frontend/dist/SomeBankingFrontend/browser /usr/share/nginx/html

EXPOSE 80