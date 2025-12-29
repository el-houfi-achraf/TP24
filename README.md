# TP 24 : Conteneurisation Spring Angular

## 📋 Description

Ce TP permet de containeriser une application Smart Home composée de :
- **Backend** : Application Spring Boot avec MySQL
- **Frontend** : Application Angular
- **Base de données** : MySQL
- **Interface d'administration** : phpMyAdmin
![alt text](image.png)
![alt text](image-1.png)
## 🏗️ Structure du Projet

```
TP24/
├── docker-compose.yml
├── Smart_Home_back/
│   ├── Dockerfile
│   ├── src/
│   └── pom.xml
├── smartHome-front/
│   ├── Dockerfile
│   ├── src/
│   └── package.json
└── README.md
```

---

## 📝 Étape 1 : Organiser la structure du projet

Pour containeriser une application Smart Home composée d'une application backend Spring Boot avec MySQL et d'une application frontend Angular, vous devez d'abord organiser correctement le projet.

### Cloner le projet

```bash
git clone https://github.com/lachgar/smarthouse.git
```

### Structure attendue

Assurez-vous que le projet est organisé correctement, en deux dossiers principaux :
- `Smart_Home_back` : pour le backend
- `smartHome-front` : pour le frontend

---

## 📝 Étape 2 : Créer les Dockerfiles

### Dockerfile Backend (`Smart_Home_back/Dockerfile`)

```dockerfile
# Stage 1: Build with Maven
FROM maven:3.8.4-openjdk-17 AS builder
WORKDIR /app
COPY ./src ./src
COPY ./pom.xml .
RUN mvn clean package

# Stage 2: Create the final image
FROM openjdk:17-jdk-alpine
VOLUME /tmp
ARG JAR_FILE=target/*.jar
COPY --from=builder /app/${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

#### Explication du Dockerfile Backend :

**Étape 1 : Build with Maven**
- `FROM maven:3.8.4-openjdk-17 AS builder` : Utilise l'image Maven 3.8.4 avec OpenJDK 17 comme base pour la première étape et la nomme "builder"
- `WORKDIR /app` : Définit le répertoire de travail à l'intérieur du conteneur comme `/app`
- `COPY ./src ./src` : Copie le répertoire source de l'application dans le conteneur
- `COPY ./pom.xml .` : Copie le fichier `pom.xml` à la racine du répertoire de travail
- `RUN mvn clean package` : Exécute Maven pour nettoyer et construire le package JAR

**Étape 2 : Create the final image**
- `FROM openjdk:17-jdk-alpine` : Utilise Alpine Linux avec OpenJDK 17 pour l'image finale légère
- `VOLUME /tmp` : Définit un volume pour les fichiers temporaires
- `ARG JAR_FILE=target/*.jar` : Définit l'argument pour le fichier JAR généré
- `COPY --from=builder /app/${JAR_FILE} app.jar` : Copie le JAR depuis l'étape builder
- `ENTRYPOINT ["java","-jar","/app.jar"]` : Définit la commande d'entrée pour exécuter l'application

---

### Dockerfile Frontend (`smartHome-front/Dockerfile`)

```dockerfile
# Stage 1: Build with Node.js
FROM node:14.15.0-alpine as builder
WORKDIR /app
COPY . .
RUN npm install
RUN npm run build

# Stage 2: Serve with Nginx
FROM nginx:alpine
COPY --from=builder /app/dist/smart-home /usr/share/nginx/html
```

#### Explication du Dockerfile Frontend :

**Étape 1 : Construction avec Node.js**
- `FROM node:14.15.0-alpine as builder` : Utilise Node.js 14.15.0 avec Alpine Linux
- `WORKDIR /app` : Définit le répertoire de travail
- `COPY . .` : Copie tous les fichiers du projet
- `RUN npm install` : Installe les dépendances npm
- `RUN npm run build` : Construit l'application Angular

**Étape 2 : Création de l'image finale avec Nginx**
- `FROM nginx:alpine` : Utilise Nginx avec Alpine Linux
- `COPY --from=builder /app/dist/smart-home /usr/share/nginx/html` : Copie les fichiers buildés vers Nginx

---

## 📝 Étape 3 : Construire les images Docker

### Fichier `docker-compose.yml`

```yaml
version: '3'
services:
  mysql:
    image: mysql:latest
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: smart-house
    ports:
      - "3306:3306"

  backend:
    build:
      context: ./Smart_Home_back
    ports:
      - "8085:8085"
    depends_on:
      mysql:
        condition: service_started
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/smart-house
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root
    healthcheck:
      test: "/usr/bin/mysql --user=root --password=root --execute \"SHOW DATABASES;\""
      interval: 5s
      timeout: 2s
      retries: 100

  frontend:
    build:
      context: ./smartHome-front
    ports:
      - "80:80"
    depends_on:
      backend:
        condition: service_started

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
      MYSQL_ROOT_PASSWORD: root
    ports:
      - "8081:80"
```

#### Explication du docker-compose.yml :

| Service | Description |
|---------|-------------|
| **mysql** | Base de données MySQL avec création automatique de la DB `smart-house` |
| **backend** | Application Spring Boot exposée sur le port 8085 |
| **frontend** | Application Angular servie via Nginx sur le port 80 |
| **phpmyadmin** | Interface d'administration MySQL sur le port 8081 |

### Construire les images

```bash
docker-compose build
```

---

## 📝 Étape 4 : Lancer les conteneurs

```bash
# Lancer en mode attaché (voir les logs)
docker-compose up

# Lancer en arrière-plan
docker-compose up -d
```

---

## 📝 Étape 5 : Vérifier l'état des conteneurs

```bash
docker-compose ps
```

Cette commande affiche l'état de tous les conteneurs définis dans le fichier docker-compose.yml.

---

## 📝 Étape 6 : Accéder à l'application

| Service | URL |
|---------|-----|
| **Frontend** | http://localhost |
| **Backend API** | http://localhost:8085 |
| **phpMyAdmin** | http://localhost:8081 |
| **MySQL** | localhost:3306 |

---

## 🛠️ Commandes utiles

```bash
# Voir les logs d'un service
docker-compose logs backend

# Arrêter les conteneurs
docker-compose down

# Arrêter et supprimer les volumes
docker-compose down -v

# Reconstruire les images
docker-compose build --no-cache

# Voir les images créées
docker images
```

---

## ⚠️ Notes importantes

1. Assurez-vous que les fichiers de configuration Spring Boot sont correctement configurés pour fonctionner avec les services Docker
2. Le backend doit utiliser `mysql` comme hostname (nom du service Docker) au lieu de `localhost`
3. Les ports 80, 8081, 8085 et 3306 doivent être disponibles sur votre machine
