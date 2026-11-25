# Étape 1 : build
FROM maven:3.9-eclipse-temurin-25 AS build
WORKDIR /app

# Dépendances d'abord, pour exploiter le cache des couches
COPY pom.xml .
RUN mvn dependency:go-offline -B

COPY src ./src
RUN mvn package -DskipTests -B

# Étape 2 : exécution
FROM eclipse-temurin:25-jre-alpine
WORKDIR /app

# Utilisateur non-root
RUN apk upgrade --no-cache \
    && addgroup -S spring \
    && adduser -S spring -G spring
COPY --from=build /app/target/*.jar app.jar
USER spring

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]


