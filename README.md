# Travelo – Conteneurisation d'une application 3-tiers

Travelo est une application web de réservation de vols (React, Spring Boot, MySQL). Elle permet de rechercher des vols (aller simple ou aller-retour), de choisir un siège et de réserver.

Ce dépôt contient la conteneurisation de l'application avec Docker, son déploiement avec Docker Compose et Docker Swarm, et un registre d'images privé.

> **Crédits :** l'application d'origine a été développée par [dall49](https://github.com/dall49/travelo-app). Ce dépôt reprend son code et son historique, puis ajoute la conteneurisation.

## Sommaire

- [Architecture](#architecture)
- [Structure du dépôt](#structure-du-dépôt)
- [Images Docker](#images-docker)
- [Prérequis](#prérequis)
- [Configuration](#configuration)
- [Option 1 : Docker Compose et registre privé](#option-1--docker-compose-et-registre-privé)
- [Option 2 : Docker Swarm](#option-2--docker-swarm)
- [Données de test](#données-de-test)
- [API REST](#api-rest)
- [Adaptations apportées à l'application](#adaptations-apportées-à-lapplication)

## Architecture

| Composant | Technologie | Port interne | Accès avec Compose | Accès avec Swarm |
|---|---|---|---|---|
| Frontend | React servi par Nginx | 3000 | `localhost:3000` | `frontend.travelo.local` (2 réplicas) |
| Backend | Spring Boot (Java 25) | 8080 | `localhost:8081` | `backend.travelo.local` (2 réplicas) |
| Base de données | MySQL | 3306 | non publiée | non publiée (1 réplica) |
| Reverse proxy | Nginx 1.27 | 80 | absent | port 80 |
| Registre privé | Registry v2 et son interface web | 5000 | `localhost:5000`, interface sur `localhost:8082` | non utilisé |

Le navigateur charge le frontend, puis appelle directement l'API du backend. Le backend est le seul à communiquer avec MySQL, sous le nom d'hôte `travelo-database`.

## Structure du dépôt

```text
.
├── docker-compose.yml          # Déploiement local (3 tiers)
├── nginx.conf                  # Reverse proxy utilisé par Swarm
├── registry/docker-compose.yml # Registre privé et interface web
├── swarm/docker-compose.yml    # Stack Docker Swarm
├── travelo_backend/
│   ├── Dockerfile
│   └── src/
└── travelo_frontend/
    ├── Dockerfile
    ├── nginx.conf              # Serveur Nginx du frontend
    └── src/
```

## Images Docker

Les deux images utilisent un **build multi-stage** : les outils de compilation ne se retrouvent pas dans l'image finale.

| Image | Étape de build | Étape d'exécution |
|---|---|---|
| Backend | `maven:3.9-eclipse-temurin-25` | `eclipse-temurin:25-jre-alpine` |
| Frontend | `node:22-alpine` | `nginxinc/nginx-unprivileged:alpine3.24` |

Bonnes pratiques appliquées :

- les dépendances sont installées avant la copie du code, pour profiter du cache des couches ;
- les conteneurs finaux s'exécutent avec un utilisateur non-root ;
- les paquets de l'image finale sont mis à jour (`apk upgrade`) et `curl` est retiré de l'image frontend ;
- les identifiants de la base sont fournis au démarrage par des fichiers `.env` non versionnés.

Les tests Maven sont ignorés pendant la construction de l'image (`-DskipTests`), car le test de démarrage a besoin d'une base MySQL.

## Prérequis

- Docker avec Docker Compose (Docker Desktop sous Windows)
- Git
- Ports libres : 3000 et 8081, plus 5000 et 8082 (Compose) ou 80 (Swarm)

## Configuration

Créez les deux fichiers suivants, absents du dépôt.

`mysql.env`, à la racine :

```env
MYSQL_ROOT_PASSWORD=<mot-de-passe>
MYSQL_DATABASE=travelo_db
```

`travelo_backend/backend.env` :

```env
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=<mot-de-passe>
```

Les deux mots de passe doivent être identiques. Le nom de la base doit rester `travelo_db`. MySQL applique le mot de passe uniquement à la première initialisation du volume.

### URL de l'API

React s'exécute dans le navigateur : l'URL du backend est donc **figée à la construction de l'image** avec l'argument `REACT_APP_API_URL`.

| Mode | Valeur |
|---|---|
| Docker Compose | `http://localhost:8081` |
| Docker Swarm | `http://backend.travelo.local` (valeur par défaut) |

Le backend n'accepte les requêtes CORS que depuis `http://localhost:3000` et `http://frontend.travelo.local`.

## Option 1 : Docker Compose et registre privé

Toutes les commandes se lancent depuis la racine du dépôt.

**1. Créer le réseau et le volume**

```bash
docker network create mydevoirnet
docker volume create mysqlvol
```

**2. Démarrer le registre privé**

```bash
docker compose -f registry/docker-compose.yml up -d
```

**3. Publier l'image MySQL dans le registre**

```bash
docker pull mysql:latest
docker tag mysql:latest localhost:5000/mysql:latest
docker push localhost:5000/mysql:latest
```

**4. Construire et publier les images de l'application**

```bash
docker build -t localhost:5000/travelo-backend:1.0.3 ./travelo_backend
docker push localhost:5000/travelo-backend:1.0.3
```

```bash
docker build --build-arg REACT_APP_API_URL=http://localhost:8081 -t localhost:5000/travelo-frontend:1.0.3 ./travelo_frontend
docker push localhost:5000/travelo-frontend:1.0.3
```

**5. Lancer l'application**

```bash
docker compose up -d
docker compose ps
```

- Application : <http://localhost:3000>
- Test de l'API : <http://localhost:8081/api/hello>
- Interface du registre : <http://localhost:8082>

Le backend peut redémarrer quelques fois, le temps que MySQL soit prêt.

**Arrêt**

```bash
docker compose down
docker compose -f registry/docker-compose.yml down
```

## Option 2 : Docker Swarm

Arrêtez d'abord le déploiement Compose, qui utilise les mêmes ports.

**1. Construire et publier les images sur Docker Hub**

Remplacez `<utilisateur>` et `<version>`, puis reportez les mêmes noms d'images dans `swarm/docker-compose.yml`.

```bash
docker login
docker build -t <utilisateur>/devoir:backend-<version> ./travelo_backend
docker build -t <utilisateur>/devoir:frontend-<version> ./travelo_frontend
docker push <utilisateur>/devoir:backend-<version>
docker push <utilisateur>/devoir:frontend-<version>
```

**2. Initialiser le cluster, le réseau et le volume**

```bash
docker swarm init
docker network create -d overlay --attachable mytravelooverlaynet
docker volume create mysqlvol
```

**3. Déployer la stack**

```bash
docker stack deploy -c swarm/docker-compose.yml travelo
docker service ls
```

**4. Déclarer les noms d'hôtes**

Ajoutez cette ligne au fichier `hosts` (`C:\Windows\System32\drivers\etc\hosts` sous Windows, `/etc/hosts` sous Linux), avec les droits administrateur :

```text
127.0.0.1 frontend.travelo.local backend.travelo.local
```

L'application est alors accessible sur <http://frontend.travelo.local>.

**Limites de ressources par réplica**

| Service | CPU | Mémoire |
|---|---|---|
| Base de données | 1.0 | 1 Go |
| Backend | 1.0 | 768 Mo |
| Frontend | 0.25 | 128 Mo |

**Mise à l'échelle et arrêt**

```bash
docker service scale travelo_backend=3
docker stack rm travelo
```

## Données de test

Hibernate crée les tables au démarrage (`ddl-auto=update`), mais **la base est vide** : aucun vol n'apparaît tant que des données n'ont pas été insérées.

Avec Docker Compose, ouvrez un client MySQL :

```bash
docker exec -it travelo-database mysql -u root -p travelo_db
```

Insérez des vols dans la table `flight`, puis leurs sièges dans la table `seats` :

- la commande `DESCRIBE flight;` affiche les colonnes à renseigner ;
- l'`id` d'une ligne de `seats` doit être égal à l'identifiant du vol (`id_flight`) ;
- chaque vol a 36 sièges (`a1` à `d9`), et la valeur `taken` désigne un siège occupé.

## API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/api/hello` | Test de disponibilité |
| GET | `/api/flights/search?from=&to=&departureDate=yyyy-MM-dd` | Recherche de vols (`returnDate` optionnel pour un aller-retour) |
| GET | `/api/seats/{flightId}` | État des sièges d'un vol |
| POST | `/api/reservations/reserve` | Réservation d'un siège (`flightId`, `seatName`, `passenger`) |

## Adaptations apportées à l'application

- identifiants MySQL remplacés par des variables d'environnement ;
- URL de l'API configurable avec `REACT_APP_API_URL` ;
- origines CORS adaptées aux deux modes de déploiement ;
- passage à Java 25 et Spring Boot 3.5.16, avec des versions de Tomcat et Jackson fixées ;
- reverse proxy Nginx adapté à la résolution DNS de Swarm.
