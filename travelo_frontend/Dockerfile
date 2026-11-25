# Étape 1 : build
FROM node:22-alpine AS build
WORKDIR /app

# Dépendances d'abord, pour exploiter le cache des couches
COPY package*.json ./
RUN npm ci

COPY . .

# URL de l'API, figée au build (React s'exécute dans le navigateur)
ARG REACT_APP_API_URL=http://backend.travelo.local
ENV REACT_APP_API_URL=$REACT_APP_API_URL
RUN npm run build

# Étape 2 : exécution
FROM nginxinc/nginx-unprivileged:alpine3.24

USER root
RUN apk upgrade --no-cache && apk del curl
USER 101

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 3000