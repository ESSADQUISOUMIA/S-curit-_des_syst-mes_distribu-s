# Distributed Banking System — Spring Cloud & Spring AI

Application bancaire en microservices construite étape par étape, en suivant la série de cours du **Pr. Mohamed YOUSSFI**, avec **PostgreSQL sous Docker** à la place de H2.

**Objectif** : illustrer une architecture microservices complète (découverte de services, passerelle, communication inter-services, résilience) et y greffer un agent IA capable d'interroger les services via le protocole **MCP**.

---

## 1. Architecture

```mermaid
flowchart TB
    client[Client: Browser / Postman / Swagger]
    chat[Chat clients: REST / Telegram / Discord]
    gateway[gateway-service :8888]
    discovery[discovery-service :8761<br/>Eureka]
    customer[customer-service :8081<br/>+ MCP server]
    account[account-service :8082<br/>+ MCP server]
    bot[ebank-bot :8084<br/>Spring AI agent + MCP client]
    llm[LLM provider<br/>Groq / OpenAI]
    cdb[(customer-db<br/>PostgreSQL :5433)]
    adb[(account-db<br/>PostgreSQL :5434)]

    client --> gateway
    gateway -- lb:// --> customer
    gateway -- lb:// --> account
    account -- OpenFeign + Resilience4J --> customer
    chat --> bot
    bot <--> llm
    bot -- MCP --> customer
    bot -- MCP --> account
    customer --> cdb
    account --> adb
    customer -. register .-> discovery
    account -. register .-> discovery
    gateway -. register / lookup .-> discovery
    bot -. register .-> discovery
```

Chaque service métier possède sa propre base PostgreSQL. La passerelle expose un point d'entrée unique, tandis que l'agent IA dialogue avec les services via MCP, sans passer par la passerelle.

---

## 2. Services

| Service | Port | Rôle |
|---|---|---|
| `discovery-service` | 8761 | Registre de services Eureka |
| `gateway-service` | 8888 | Point d'entrée unique, route les requêtes vers les services |
| `customer-service` | 8081 | Gestion des clients (Spring Data REST) + serveur MCP |
| `account-service` | 8082 | Comptes bancaires, enrichis avec les données client via OpenFeign + serveur MCP |
| `ebank-bot` | 8084 | Agent IA (Spring AI + client MCP) exposé en REST, Telegram et Discord |
| `customer-db` | 5433 | PostgreSQL pour `customer-service` |
| `account-db` | 5434 | PostgreSQL pour `account-service` |

---

## 3. Stack technique

| Domaine | Technologie |
|---|---|
| Langage | Java 21 |
| Framework | Spring Boot 4.1.1, Spring Cloud 2025.1.3 |
| Persistance | Spring Data JPA, Spring Data REST, PostgreSQL 18 |
| Communication | OpenFeign, Spring Cloud LoadBalancer |
| Résilience | Resilience4J (circuit breaker) |
| Découverte / Routage | Eureka, Spring Cloud Gateway (WebFlux) |
| IA | Spring AI 2.0, MCP (Streamable HTTP), Groq (API compatible OpenAI) |
| Canaux de chat | TelegramBots 10, JDA 6 (Discord) |
| Docs / Tests | springdoc OpenAPI (Swagger UI), Postman, MCP Inspector |
| Infrastructure | Docker Compose |
| Données de test | Datafaker |

---

## 4. Démarrage

### Prérequis

- JDK 21
- Docker et Docker Compose
- IntelliJ IDEA (ou tout autre IDE) — le wrapper Maven est inclus dans chaque module

### 1. Variables d'environnement

Copier `.env.example` vers `.env` à la racine du projet, puis renseigner les valeurs réelles : mots de passe des bases, `GROQ_API_KEY`, `TELEGRAM_BOT_TOKEN`, `DISCORD_BOT_TOKEN`. Le fichier `.env` est ignoré par Git.

### 2. Démarrer les bases de données

Lancer `docker compose up -d` depuis la racine du projet, puis attendre que les deux conteneurs soient `healthy`.

### 3. Démarrer les services (dans cet ordre)

1. `discovery-service`
2. `customer-service`
3. `account-service`
4. `gateway-service`
5. `ebank-bot` — en dernier, car il se connecte aux serveurs MCP au démarrage

### 4. Vérifier

| URL | Résultat attendu |
|---|---|
| http://localhost:8761 | Tableau de bord Eureka avec 4 services enregistrés |
| http://localhost:8888/customers | Clients via la passerelle |
| http://localhost:8888/accounts | Comptes avec leur client |
| http://localhost:8888/customer-service/customers | Idem, en utilisant le nom du service |
| http://localhost:8081/swagger-ui.html | Documentation de l'API Customer |
| http://localhost:8082/swagger-ui.html | Documentation de l'API Account |
| http://localhost:8084/chat?query=List%20the%20customers | Réponse de l'agent IA via les outils MCP |

Une collection Postman est disponible dans [`postman/`](postman/ebank.postman_collection.json).

---

## 5. Parties du projet

| # | Branche | Contenu | Doc |
|---|---|---|---|
| 1 | `feature/core-services` | Services Customer & Account, OpenFeign, Resilience4J, Eureka, Gateway, Swagger, Postman | [docs/01-core-services.md](docs/01-core-services.md) |
| 2 | `feature/ai-agent` | Serveurs MCP, agent Spring AI avec mémoire, bots REST / Telegram / Discord | [docs/02-ai-agent.md](docs/02-ai-agent.md) |
| 3 | _à venir_ | Frontend Angular | _coming next_ |

---

## 6. Convention de commits

Les commits suivent [Conventional Commits](https://www.conventionalcommits.org) : `type(scope): résumé`, avec un corps expliquant le quoi et le pourquoi.

Types utilisés : `feat`, `fix`, `refactor`, `chore`, `build`, `docs`.

---

