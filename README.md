# Crypto Trading Simulator

A Java 21 / Spring Boot foundation for a cryptocurrency **paper-trading** backend. The intended service gives each account a virtual USD balance, reads public Binance market prices, and executes market orders without moving real funds. This repository currently contains the application bootstrap, infrastructure configuration, initial database schema, and API request examples. Feature endpoints and trading behavior remain implementation work.

The implementation guide is [Crypto_Trading_Simulator___Technical_Specification.docx](Crypto_Trading_Simulator___Technical_Specification.docx). Its requirements govern the planned service; this README describes the scaffold and the architecture to build toward.

## Contents

- [System architecture](#system-architecture)
- [Technology and design boundaries](#technology-and-design-boundaries)
- [Repository layout](#repository-layout)
- [Prerequisites](#prerequisites)
- [Run locally](#run-locally)
- [Configuration](#configuration)
- [API examples](#api-examples)
- [WebSocket client example](#websocket-client-example)
- [Implementation roadmap](#implementation-roadmap)
- [Operational notes](#operational-notes)

## System architecture

```mermaid
flowchart LR
    Client[API client / future UI]
    subgraph App[Spring Boot application]
        REST[REST controllers]
        Auth[JWT authentication]
        Domain[Auth · Trading · Portfolio · Analytics · Admin services]
        Price[Price registry]
        Binance[Binance REST + WebSocket client]
        STOMP[STOMP / SockJS broker]
        RedisPub[Redis publisher / subscriber]
        JPA[Spring Data JPA + Flyway]
    end
    MySQL[(MySQL 8)]
    Redis[(Redis 7)]
    Exchange[Binance market data]

    Client -->|HTTPS / JSON| REST
    Client <-->|STOMP over WebSocket| STOMP
    REST --> Auth
    REST --> Domain
    Domain --> Price
    Domain --> JPA
    JPA --> MySQL
    Binance <-->|Ticker stream + seed requests| Exchange
    Binance --> Price
    Price --> RedisPub
    RedisPub <--> Redis
    RedisPub --> STOMP
    RedisPub --> Price
```

### Price and order flow

```mermaid
sequenceDiagram
    participant B as Binance
    participant I as Ingestion client
    participant P as In-memory PriceRegistry
    participant R as Redis pub/sub
    participant W as STOMP clients
    participant C as REST client
    participant T as Trade service
    participant D as MySQL

    B->>I: ticker WebSocket frame
    I->>P: validate and store newer tick
    I->>R: publish prices:ticks
    R-->>P: update other app instances
    R-->>W: broadcast /topic/prices/{symbol}
    C->>T: market order (symbol, quantity)
    T->>D: lock user and holding rows
    T->>P: read fresh in-memory price
    T->>D: update balance, holding, immutable trade
    D-->>T: commit
    T-->>W: post-commit trade and portfolio events
```

**Trust and consistency boundaries:** MySQL is the durable source for users, holdings, trades, watchlists and pair configuration. Flyway owns schema changes; Hibernate is configured with `ddl-auto: validate`. The in-memory registry supplies the execution price, so a trade must fail when no fresh price exists. Redis carries price fan-out and leaderboard cache data; Redis outages must not stop local trading or local price broadcasts. WebSocket notifications are sent only after a successful database commit.

## Technology and design boundaries

| Area | Planned choice |
| --- | --- |
| Runtime | Java 21, Maven 3.9, Spring Boot 3.3.x |
| API and security | Spring MVC, Bean Validation, Spring Security, JWT (HS256), BCrypt |
| Live updates | STOMP with SockJS fallback and Spring's simple broker |
| Persistence | Spring Data JPA, MySQL 8 / InnoDB, Flyway |
| Cache and fan-out | Redis 7 |
| Market prices | Binance public REST and combined WebSocket ticker streams |
| API documentation | springdoc OpenAPI / Swagger UI |
| Operations | Actuator, Micrometer, Docker Compose |
| Test foundation | JUnit 5, Mockito, AssertJ, Testcontainers, Awaitility |

All financial values are planned as `BigDecimal` in Java and `DECIMAL(18,8)` in MySQL. The product supports immediate market buys and sells using virtual funds. Limit orders, margin, leverage, shorting, fees, real-money payments, and a frontend are outside the specification. A small manual WebSocket test page may be added later.

## Repository layout

```text
.
├── src/main/java/com/example/cryptosim/
│   ├── admin/          # Admin APIs, pair management, resets, audit
│   ├── analytics/      # FIFO realized PnL and leaderboard
│   ├── auth/           # Registration, JWT, refresh-token rotation
│   ├── common/         # API errors, exception mapping, money/symbol helpers
│   ├── config/         # Security, Redis, Jackson, WebSocket, app properties
│   ├── portfolio/     # Holdings and portfolio valuation
│   ├── price/          # Binance clients, registry, Redis price fan-out
│   ├── trade/          # Atomic market order execution and history
│   ├── watchlist/      # Per-user saved symbols
│   └── ws/             # STOMP authentication, authorization, sessions
├── src/main/resources/
│   ├── application.yml
│   └── db/migration/V1__init.sql
├── src/test/java/      # Unit and Testcontainers integration tests (to add)
├── Dockerfile
├── docker-compose.yml
├── pom.xml
├── DECISIONS.md
└── requests.http       # REST request collection for the specified API
```

The feature packages are architectural seams for implementation. They are not populated with controllers or business behavior yet.

## Prerequisites

- Docker Desktop with Docker Compose v2
- Java 21 and Maven 3.9+ for running the app outside Docker
- Network access to the configured Binance market-data endpoints for live prices
- A REST client that supports the `.http` format for the request collection

## Run locally

Start MySQL, Redis, and the application in containers:

```powershell
docker compose up --build
```

The app listens on `http://localhost:8080`. The initial scaffold exposes Actuator health at `/actuator/health` and OpenAPI UI at `/swagger-ui.html`; business API routes listed in this README are planned and are not implemented yet. Stop the stack with `Ctrl+C`; remove containers with `docker compose down`. Persistent MySQL data remains in the `mysql-data` volume. To reset local data, run `docker compose down -v`.

For a local Maven run, start only the dependencies with `docker compose up -d mysql redis`, then run:

```powershell
$env:SPRING_DATASOURCE_URL = "jdbc:mysql://localhost:3306/crypto_sim?connectionTimeZone=UTC&sessionVariables=innodb_lock_wait_timeout=5"
$env:SPRING_DATASOURCE_USERNAME = "crypto_sim"
$env:SPRING_DATASOURCE_PASSWORD = "crypto_sim"
$env:SPRING_DATA_REDIS_HOST = "localhost"
mvn spring-boot:run
```

## Configuration

The configuration below is for local development. Do not reuse local database credentials or place production secrets in source control.

| Variable | Required | Default / example | Purpose |
| --- | --- | --- | --- |
| `SPRING_DATASOURCE_URL` | No | `jdbc:mysql://localhost:3306/crypto_sim?...` | MySQL connection; use UTC and the configured lock timeout |
| `SPRING_DATASOURCE_USERNAME` | No | `crypto_sim` | MySQL application user |
| `SPRING_DATASOURCE_PASSWORD` | No for local Compose | `crypto_sim` | MySQL application password; override outside local development |
| `MYSQL_ROOT_PASSWORD` | No for local Compose | `local_root_only` | MySQL root password used by the container health check |
| `SPRING_DATA_REDIS_HOST` | No | `localhost` (Compose: `redis`) | Redis hostname |
| `SPRING_DATA_REDIS_PORT` | No | `6379` | Redis port |
| `APP_PRICE_INGEST_ENABLED` | No | `true` | Enables the Binance ingestion process; exactly one deployed instance may enable it |
| `APP_BINANCE_WS_BASE_URL` | No | `wss://stream.binance.com:9443` | Binance WebSocket base URL |
| `APP_BINANCE_REST_BASE_URL` | No | `https://api.binance.com` | Binance REST base URL |
| `APP_CORS_ALLOWED_ORIGINS` | No | `http://localhost:3000` | Allowed browser and WebSocket origins |
| `JWT_SECRET` | When auth is implemented | At least 32 bytes, environment only | HS256 signing key; no default is permitted by the specification |
| `ADMIN_EMAIL` | When admin seeding is implemented | Unset | Optional initial admin email |
| `ADMIN_PASSWORD` | When admin seeding is implemented | Unset | Optional initial admin password |

The starter configuration currently binds the database, Redis, CORS, price, and Binance settings. JWT and admin behavior are roadmap items and will require their environment values when those modules are implemented.

## API examples

The complete request set is in [`requests.http`](requests.http). It includes every endpoint in section 15.1 of the technical specification. The following flows show the intended request shapes; they return not-found until the corresponding feature milestone is implemented.

The following Bash examples use `curl` and `jq` to show the intended register, login, buy, portfolio, and leaderboard flow:

```bash
BASE_URL=http://localhost:8080
EMAIL=trader@example.com
PASSWORD=PaperTrade123

curl -sS -X POST "$BASE_URL/api/auth/register" \
  -H 'Content-Type: application/json' \
  -d "{\"email\":\"$EMAIL\",\"password\":\"$PASSWORD\",\"displayName\":\"sample_trader\"}"

ACCESS_TOKEN=$(curl -sS -X POST "$BASE_URL/api/auth/login" \
  -H 'Content-Type: application/json' \
  -d "{\"email\":\"$EMAIL\",\"password\":\"$PASSWORD\"}" | jq -r '.accessToken')

curl -sS -X POST "$BASE_URL/api/trade/buy" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"symbol":"BTCUSDT","quantity":"0.00100000","clientOrderId":"first-btc-buy"}'

curl -sS "$BASE_URL/api/portfolio" \
  -H "Authorization: Bearer $ACCESS_TOKEN"

curl -sS "$BASE_URL/api/leaderboard?limit=50" \
  -H "Authorization: Bearer $ACCESS_TOKEN"
```

REST error responses will use the common structured envelope defined in the spec, including a trace ID. Price, order, portfolio, and analytics fields will represent decimals as JSON strings.

## WebSocket client example

The planned STOMP endpoint is `/ws` with SockJS fallback. Browser clients provide the access token in the STOMP `CONNECT` frame because the SockJS handshake cannot carry the authorization header.

Install the client packages in a future UI or manual client:

```sh
npm install @stomp/stompjs sockjs-client
```

```javascript
import { Client } from "@stomp/stompjs";
import SockJS from "sockjs-client";

const accessToken = "replace-with-access-token";
const client = new Client({
  webSocketFactory: () => new SockJS("http://localhost:8080/ws"),
  connectHeaders: { Authorization: `Bearer ${accessToken}` },
  reconnectDelay: 5000,
  onConnect: () => {
    client.subscribe("/topic/prices/BTCUSDT", frame => {
      console.log("Price tick", JSON.parse(frame.body));
    });
    client.subscribe("/user/queue/trades", frame => {
      console.log("Trade confirmation", JSON.parse(frame.body));
    });
    client.subscribe("/user/queue/prices", frame => {
      console.log("Current price snapshot", JSON.parse(frame.body));
    });
    client.publish({
      destination: "/app/subscribe",
      body: JSON.stringify({ symbol: "BTCUSDT" }),
    });
  },
  onStompError: frame => console.error("STOMP error", frame.headers, frame.body),
});

client.activate();
```

The client subscribes to `/topic/prices/{symbol}` for ongoing ticks and sends `/app/subscribe` to request the current snapshot. Trade confirmations are planned for `/user/queue/trades`. The authorization and subscription rules are documented in the specification's WebSocket section.

## Implementation roadmap

Work through the milestones in order and commit after each complete slice:

1. **Skeleton (current):** Maven project, app configuration, Flyway schema, Docker Compose, architecture docs, and request collection.
2. **Auth:** registration, login, JWT filter, refresh rotation, logout, lockout, admin seeding.
3. **Price feed:** exact-decimal tick parsing, registry, Binance REST seed and reconnecting stream, Redis fan-out, health indicator.
4. **WebSocket:** STOMP authentication, destination checks, initial snapshots, session tracking, post-commit events.
5. **Trading and portfolio:** row locking, idempotent orders, BigDecimal rules, valuation and transaction events.
6. **Watchlist, history and analytics:** filters, FIFO realized PnL, leaderboard cache.
7. **Admin and hardening:** pair controls, resets, audit, metrics, scheduled jobs, OpenAPI, and the full test matrix.

The target verification command from the specification is `mvn verify`. It is not a claim that the current scaffold already passes the completion criteria. Add the unit, integration, concurrency, and WebSocket tests alongside their implementation.

## Operational notes

- **Single Binance ingester:** exactly one application instance in a deployment may run with `APP_PRICE_INGEST_ENABLED=true`. Other instances should set it to `false` and receive ticks through Redis.
- **Exchange availability:** Binance may be unreachable or geo-blocked. The final implementation must still start, report the Binance health component as down, and reject orders when prices are missing or stale. Override the two Binance base URLs when required.
- **Persistence:** schema changes belong in new Flyway migrations. Do not change Hibernate from `ddl-auto: validate`.
- **Financial precision:** do not use `double` or `float` in financial values, DTOs, tests, or calculations. Never silently round request quantities beyond eight decimal places.
- **Production setup:** use strong environment-provided credentials, a managed database and Redis, restrictive CORS, and the `prod` profile with Swagger disabled as the production milestone is implemented.
