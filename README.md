# Médiathèque — application web Java (Jakarta EE)

Application de gestion de médiathèque développée dans le cadre du titre professionnel **CDA (Concepteur développeur d'applications)**.

## Stack

- **Java 17**, packaging WAR (déploiement Tomcat)
- **Jakarta Servlet 6**, **JSP / JSTL 3.0** pour les vues
- **Hibernate 6.4 / JPA 3.1** pour la persistance
- **PostgreSQL** (driver 42.7)
- **Docker Compose** pour l'environnement de développement

## Structure

```
DIAGRAMME/          Conception : modélisation et schémas
src/                Code source (servlets, entités, vues JSP)
target/             Build Maven
docker-compose.yml  Base PostgreSQL et environnement
pom.xml             Dépendances et configuration Maven
```

## Lancer le projet

```bash
# Base de données
docker compose up -d

# Build
mvn clean package

# Déploiement du WAR sur Tomcat, puis accès à l'application
```

## Auteur

Ody Bien-Eugène — [profil GitHub](https://github.com/odybieneugene)
