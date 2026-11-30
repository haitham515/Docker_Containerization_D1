# Travelo – Conteneurisation

Travelo est une application de réservation de vols en 3 tiers (React, Spring Boot, MySQL). Ce dépôt contient sa conteneurisation avec Docker et son déploiement avec Docker Compose ou Docker Swarm.

> Application d'origine développée par [dall49](https://github.com/dall49/travelo-app).

## Architecture

| Service | Technologie | Port |
|---|---|---|
| Frontend | React, Nginx | 3000 |
| Backend | Spring Boot (Java 25) | 8081 |
| Base de données | MySQL | non publié |
| Registre privé (Compose) | Docker Registry et interface web | 5000, 8082 |
| Reverse proxy (Swarm) | Nginx | 80 |

Les images du frontend et du backend sont construites en multi-stage et s'exécutent avec un utilisateur non-root.

## Images Docker Hub

Les images sont publiées dans le dépôt [haiach/devoir](https://hub.docker.com/r/haiach/devoir).

| Image | Tag |
|---|---|
| Frontend | `haiach/devoir:frontend-1.0.4` |
| Backend | `haiach/devoir:backend-1.0.4` |

## Prérequis

Docker avec Docker Compose (Docker Desktop sous Windows).

## Configuration

Créez ces deux fichiers, avec le même mot de passe.

`mysql.env` :

```env
MYSQL_ROOT_PASSWORD=<mot-de-passe>
MYSQL_DATABASE=travelo_db
```

`travelo_backend/backend.env` :

```env
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=<mot-de-passe>
```

## Déploiement avec Docker Compose

Depuis la racine du dépôt :

```bash
# Réseau, volume et registre privé
docker network create mydevoirnet
docker volume create mysqlvol
docker compose -f registry/docker-compose.yml up -d

# Image MySQL
docker pull mysql:latest
docker tag mysql:latest localhost:5000/mysql:latest
docker push localhost:5000/mysql:latest

# Images de l'application
docker build -t localhost:5000/travelo-backend:1.0.3 ./travelo_backend
docker build --build-arg REACT_APP_API_URL=http://localhost:8081 -t localhost:5000/travelo-frontend:1.0.3 ./travelo_frontend
docker push localhost:5000/travelo-backend:1.0.3
docker push localhost:5000/travelo-frontend:1.0.3

# Lancement
docker compose up -d
```

- Application : <http://localhost:3000>
- Registre : <http://localhost:8082>

Arrêt : `docker compose down`

## Déploiement avec Docker Swarm

La stack utilise directement les images publiées sur Docker Hub : aucune construction n'est nécessaire. Arrêtez d'abord le déploiement Compose, puis lancez :

```bash
# Cluster et déploiement (ignorez la création du volume s'il existe déjà)
docker swarm init
docker network create -d overlay --attachable mytravelooverlaynet
docker volume create mysqlvol
docker stack deploy -c swarm/docker-compose.yml travelo
```

Ajoutez cette ligne au fichier `hosts` de votre machine :

```text
127.0.0.1 frontend.travelo.local backend.travelo.local
```

Application : <http://frontend.travelo.local>

Arrêt : `docker stack rm travelo`
