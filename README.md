# SA-Backend - Sentiment Analysis API

API Spring Boot pour analyser et stocker les avis utilisateurs (sentiments).

## 📋 Table des matières

- [Démarrage rapide](#démarrage-rapide)
- [Configuration](#configuration)
- [Endpoints API](#endpoints-api)
- [Exemples d'utilisation](#exemples-dutilisation)
- [Structure du projet](#structure-du-projet)
- [Technologie](#technologie)

---

## 🚀 Démarrage rapide

### Prérequis

- Java 25+ (ou 17/21 LTS recommandé)
- Docker & Docker Compose
- Maven (inclus via `mvnw`)

### Étapes

1. **Démarrer les services Docker** (MariaDB + Adminer)

   Depuis la racine du projet :
   ```bash
   cd src/main/resources
   docker-compose up -d
   ```

   Vérifie que les conteneurs tournent :
   ```bash
   docker ps
   ```

2. **Initialiser la base de données** (créer tables)

   Depuis la racine du projet :
   ```bash
   docker-compose -f src/main/resources/docker-compose.yaml exec -T db mysql -u sauser -psapassword sabackenddb < src/sa.sql
   ```

3. **Démarrer l'application Spring Boot**

   Depuis la racine du projet :
   ```bash
   .\mvnw.cmd spring-boot:run
   ```

   Ou si tu préfères lancer le JAR directement :
   ```bash
   .\mvnw.cmd clean package -DskipTests
   java -jar target/sa-backend-0.0.1-SNAPSHOT.jar
   ```

4. **Vérifier que tout fonctionne**

   - **API Spring Boot** : http://localhost:8081/api
   - **Adminer (gestion BD)** : http://localhost:8080
   - **Logs** : vérifier qu'il n'y a pas d'erreur de connexion

---

## ⚙️ Configuration

### Base de données

Fichier : `src/main/resources/application.properties`

```properties
spring.application.name=sa-backend
spring.datasource.url=jdbc:mariadb://localhost:3307/sabackenddb
spring.datasource.username=sauser
spring.datasource.password=sapassword
spring.datasource.driver-class-name=org.mariadb.jdbc.Driver
spring.jpa.database-platform=org.hibernate.dialect.MariaDBDialect
spring.jpa.hibernate.ddl-auto=update

server.port=8081
server.servlet.context-path=/api
```

### Docker Compose

Fichier : `src/main/resources/docker-compose.yaml`

- **MariaDB 10.7** sur le port `3307` (accès local)
- **Adminer** sur le port `8080`
- Base : `sabackenddb`
- Utilisateur : `sauser` / `sapassword`
- Root : `root` / `root`

---

## 📡 Endpoints API

### 1. **Clients**

#### GET `/clients` — Lister tous les clients
```bash
curl http://localhost:8081/api/clients
```

**Réponse (200 OK)** :
```json
[
  {
    "id": 1,
    "email": "user@example.com"
  }
]
```

#### GET `/clients/{id}` — Récupérer un client par ID
```bash
curl http://localhost:8081/api/clients/1
```

**Réponse (200 OK)** :
```json
{
  "id": 1,
  "email": "user@example.com"
}
```

**Réponse (404 Not Found)** si le client n'existe pas.

#### POST `/clients` — Créer un client
```bash
curl -X POST http://localhost:8081/api/clients \
  -H "Content-Type: application/json" \
  -d '{
    "email": "john@example.com",
    "password": "mypassword123"
  }'
```

**Réponse (201 Created)** :
```json
{
  "id": 1,
  "email": "john@example.com"
}
```

**Réponse (400 Bad Request)** si `email` ou `password` manquent.

**Réponse (409 Conflict)** si l'email existe déjà.

---

### 2. **Sentiments (Avis)**

#### GET `/sentiments` — Lister tous les sentiments
```bash
curl http://localhost:8081/api/sentiments
```

**Réponse (200 OK)** :
```json
[
  {
    "id": 1,
    "texte": "Très bon produit !",
    "type": "positive",
    "clientId": 1,
    "createdAt": "2025-12-22T17:49:00"
  }
]
```

#### POST `/sentiments` — Créer un sentiment
```bash
curl -X POST http://localhost:8081/api/sentiments \
  -H "Content-Type: application/json" \
  -d '{
    "texte": "Excellent service, très satisfait!",
    "type": "positive",
    "clientId": 1
  }'
```

**Réponse (201 Created)** :
```json
{
  "id": 2,
  "texte": "Excellent service, très satisfait!",
  "type": "positive",
  "clientId": 1,
  "createdAt": "2025-12-22T17:50:00"
}
```

**Réponse (400 Bad Request)** si `texte` ou `type` manquent.

**Paramètres** :
- `texte` (required) : le contenu de l'avis (max 1000 caractères)
- `type` (required) : le sentiment (ex: `positive`, `negative`, `neutral` — max 20 caractères)
- `clientId` (optional) : ID du client qui a donné l'avis (nullable)

---

### 3. **Tests** (Legacy)

#### GET `/test/list` — Liste de test
```bash
curl http://localhost:8081/api/test/list
```

**Réponse** :
```json
["chaine de caractère 1", "chaine de caractère 2", "chaine de caractère 3"]
```

#### GET `/test/string` — String de test
```bash
curl http://localhost:8081/api/test/string
```

**Réponse** :
```json
{"chain de caractère"}
```

---

## 💡 Exemples d'utilisation

### PowerShell

**Créer un client** :
```powershell
$body = @{
    email = "alice@example.com"
    password = "pass123"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8081/api/clients" `
  -Method Post `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body
```

**Créer un sentiment** :
```powershell
$body = @{
    texte = "Produit de très bonne qualité"
    type = "positive"
    clientId = 1
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:8081/api/sentiments" `
  -Method Post `
  -Headers @{"Content-Type"="application/json"} `
  -Body $body
```

**Lister tous les sentiments** :
```powershell
Invoke-RestMethod -Uri "http://localhost:8081/api/sentiments" -Method Get
```

### Bruno / Postman

Un dossier `Test api/` contient déjà des requêtes Bruno. Importe-les et personnalise les URLs/payloads.

---

## 📁 Structure du projet

```
sa-backend/
├── src/
│   ├── main/
│   │   ├── java/tech/elijah/sa_backend/
│   │   │   ├── SaBackendApplication.java          # Point d'entrée Spring Boot
│   │   │   ├── Controllers/
│   │   │   │   ├── ClientController.java          # Endpoints /clients
│   │   │   │   └── SentimentController.java       # Endpoints /sentiments
│   │   │   ├── entites/
│   │   │   │   ├── Client.java                    # Entité JPA
│   │   │   │   └── Sentiment.java                 # Entité JPA
│   │   │   └── repositories/
│   │   │       ├── ClientRepository.java          # Spring Data JPA
│   │   │       └── SentimentRepository.java       # Spring Data JPA
│   │   └── resources/
│   │       ├── application.properties             # Configuration Spring
│   │       └── docker-compose.yaml                # Services Docker
│   └── test/
│       └── java/tech/elijah/sa_backend/
│           └── SaBackendApplicationTests.java     # Tests
├── pom.xml                                        # Dépendances Maven
├── mvnw / mvnw.cmd                                # Wrapper Maven
├── sa.sql                                         # Schéma SQL
└── README.md                                      # Ce fichier
```

---

## 🛠️ Technologie

- **Java** : 25 (recommandé : 17 ou 21 LTS)
- **Spring Boot** : 4.0.1
- **Spring Data JPA** : intégré
- **Hibernate** : 7.2.0
- **MariaDB** : 10.7 (via Docker)
- **Build** : Maven 3.x
- **Base de données** : MariaDB 10.7 sur Docker

### Dépendances principales

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.mariadb.jdbc</groupId>
    <artifactId>mariadb-java-client</artifactId>
    <scope>runtime</scope>
</dependency>
```

---

## ⚠️ Notes importantes

1. **Sécurité** : Les mots de passe sont stockés en clair (⚠️ **À HASHER en production** avec BCrypt).
2. **CORS** : Pas de configuration CORS actuellement — ajoute si tu accèdes depuis un frontend externe.
3. **Validation** : La validation minimaliste peut être améliorée avec `@Valid` et `spring-boot-starter-validation`.
4. **Logging** : Utilise les logs par défaut de Spring Boot. Ajoute SLF4J + Logback si besoin.

---

## 🐛 Dépannage

### "Connection refused" au démarrage

- Vérifie que Docker tourne : `docker ps`
- Redémarre les conteneurs : `docker-compose -f src/main/resources/docker-compose.yaml restart`

### Tables n'existent pas

- Réexécute le script SQL : `docker-compose -f src/main/resources/docker-compose.yaml exec -T db mysql -u sauser -psapassword sabackenddb < src/sa.sql`

### Port 8081 déjà utilisé

- Change le port dans `application.properties` : `server.port=8082`

### Accès Adminer impossible

- Vérifie que le conteneur `adminer` tourne : `docker ps | grep adminer`
- Visite http://localhost:8080

---

## 📞 Support

Pour toute question ou problème, consulte :
- Les logs Spring Boot : `.\mvnw.cmd spring-boot:run`
- Les logs Docker : `docker logs <container-id>`
- Les fichiers SQL et configuration : `src/main/resources/`

Bon développement ! 🚀
#   s a - b a c k e n d  
 