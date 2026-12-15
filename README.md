# 🏦 EBank MS — Banking Microservices Platform with an AI Assistant

A full-stack banking demo built around **Spring Boot 4**, **Spring Cloud**, **Spring AI**, **Eureka**, **Spring Cloud Gateway**, **OpenFeign**, **Resilience4j**, **MCP** and an **Angular 21** frontend.

It exposes customer and bank-account services through a discovery-based API gateway, publishes banking operations as **MCP tools**, and lets an LLM assistant (OpenAI `gpt-4o`) answer questions and perform operations via **REST, streaming HTTP, Discord, and a web chat UI**.

![Java](https://img.shields.io/badge/Java-21+-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.1.2-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-2025.1.4-6DB33F)
![Spring AI](https://img.shields.io/badge/Spring_AI-2.0.1-6DB33F)
![Angular](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Streamable_HTTP-blueviolet)

---

## ✅ Project status

**Core platform verified locally on 15 December 2026.**

| Verification | Result |
|---|---|
| Service compilation and startup | ✅ `discovery-service`, `customer-service`, `ebank-service`, `gateway-service` running |
| Eureka registration | ✅ `CUSTOMER-SERVICE`, `EBANK-SERVICE`, `GATEWAY-SERVICE` — all `UP` |
| REST APIs and seeded demo data | ✅ 3 customers, 15 bank accounts |
| Gateway dynamic routing | ✅ `/CUSTOMER-SERVICE/**` and `/EBANK-SERVICE/**` proxy correctly |
| CORS from the Angular origin | ✅ preflight `200`, `Access-Control-Allow-Origin: *` |
| MCP tool servers | ✅ 3 customer tools + 3 account tools listed |
| AI bot ↔ MCP wiring | ✅ both MCP clients complete the handshake at startup |
| Angular production build | ✅ bundle generated, dev server responds on `:4200` |
| Backend context tests | ✅ 5/6 modules pass (bot test needs Discord TLS access — see *Known issues*) |
| Angular unit tests | ⚠️ default scaffold specs still need updating |

---

## 📸 Screenshots

<!--
Add your screenshots to the docs/screenshots/ folder using the file names below.
They will render automatically on GitHub.
Suggested order: run the full stack, open each URL, and capture the visible result.
-->

### Accounts page

The Angular accounts table loaded through the gateway, with the 15 seeded accounts.

![Accounts page](docs/screenshots/accounts.png)

### AI chatbot

A streamed, Markdown-rendered answer from the assistant in the web UI.

![Chatbot UI](docs/screenshots/chatbot.png)

### Eureka dashboard

All services registered and `UP` in the discovery server.

![Eureka dashboard](docs/screenshots/eureka.png)

### Swagger UI

The generated OpenAPI documentation for the account service.

![Swagger UI](docs/screenshots/swagger.png)

> Suggested captures:
> 1. `http://localhost:4200/accounts`
> 2. `http://localhost:4200/bot-ui` after asking a question
> 3. `http://localhost:8761`
> 4. `http://localhost:8057/swagger-ui/index.html`

---

## ✨ Highlights

- **5 Spring Boot 4.1.2 services** on Java 21+, all registered with Eureka.
- **Dynamic API gateway** built with `DiscoveryClientRouteDefinitionLocator` — no hard-coded routes.
- **OpenFeign** for customer lookups from the account service.
- **Resilience4j circuit breaker** with a fallback customer when `customer-service` is unavailable.
- **Spring AI MCP servers** exposing banking operations as LLM-callable tools.
- **AI assistant** with conversation memory, blocking + streaming chat endpoints, and Discord integration.
- **Angular 21** standalone components, signals, async pipes, an HTTP loading interceptor, Bootstrap UI and live Markdown rendering.
- **OpenAPI / Swagger UI** on the REST services, **Actuator** health endpoints, and an H2 console.
- **Seed data** created automatically at startup.

---

## 🏗 Architecture

```
                          ┌──────────────────────────────────┐
                          │      Angular 21 SPA  :4200       │
                          │   /accounts        /bot-ui       │
                          └────────────────┬─────────────────┘
                                           │ HTTP + CORS
                          ┌────────────────▼─────────────────┐
                          │      gateway-service  :9999      │
                          │  dynamic routes: /SERVICE-ID/**  │
                          └────────┬─────────────────┬───────┘
                                   │                 │
                  ┌────────────────▼──────┐   ┌──────▼──────────────────┐
                  │  customer-service     │   │  ebank-service          │
                  │  :8056                │◄──┤  :8057                  │
                  │  H2 · JPA · MCP server│   │  H2 · JPA · Feign · CB  │
                  └──────────▲────────────┘   │  MCP server             │
                             │                └──────────▲──────────────┘
                             │  MCP streamable HTTP      │
                             └────────────┬───────────────┘
                                          │
                          ┌───────────────▼──────────────────┐
                          │         ebank-bot  :8058         │
                          │  Spring AI ChatClient            │
                          │  OpenAI gpt-4o · chat memory     │
                          │  REST /chat · /chatStream        │
                          │  Discord listener                │
                          └──────────────────────────────────┘

              discovery-service :8761 (Eureka) ◄── every service registers
```

### How a request flows

1. **Accounts page** → Angular calls the gateway → gateway discovers `EBANK-SERVICE` in Eureka and proxies to `:8057`.
2. **Account details** → `ebank-service` enriches the account with a customer fetched from `customer-service` via Feign. If the call fails, the Resilience4j fallback returns a placeholder customer.
3. **Chatbot** → Angular streams text from the gateway → `ebank-bot` → Spring AI ChatClient → the LLM selects MCP tools → `customer-service` / `ebank-service` execute real operations → the answer streams back token by token.
4. The same assistant is reachable from **Discord**, where each Discord channel is used as the conversation ID.

---

## 🧩 Services and ports

| Service | Port | Responsibility | Key dependencies |
|---|---:|---|---|
| `discovery-service` | **8761** | Eureka service registry and dashboard | Spring Cloud Netflix Eureka |
| `customer-service` | **8056** | Customer CRUD + MCP tool server | JPA, H2, Spring AI MCP server, Springdoc |
| `ebank-service` | **8057** | Bank accounts + MCP tool server | JPA, H2, Feign, Resilience4j, MCP server |
| `gateway-service` | **9999** | API gateway, dynamic routing, CORS | Spring Cloud Gateway (WebFlux), Eureka client |
| `ebank-bot` | **8058** | AI assistant REST + Discord bot | Spring AI, OpenAI, MCP client, JDA |
| `angular-front` | **4200** | Web UI (accounts + chatbot) | Angular 21, Bootstrap 5, ngx-markdown |

---

## 🔌 API reference

### Through the gateway (recommended)

Routes are generated automatically from the Eureka service ID, **in uppercase**:

| Method | Path | Description |
|---|---|---|
| `GET` | `/CUSTOMER-SERVICE/customers` | List all customers |
| `GET` | `/CUSTOMER-SERVICE/customers/{id}` | Get one customer |
| `POST` | `/CUSTOMER-SERVICE/customers` | Create a customer |
| `GET` | `/EBANK-SERVICE/accounts` | List all bank accounts |
| `GET` | `/EBANK-SERVICE/accounts/{id}` | Get one account + its customer |
| `POST` | `/EBANK-SERVICE/accounts` | Create an account |
| `GET` | `/EBANK-BOT/chat?query=...&conversationId=...` | Blocking assistant answer |
| `GET` | `/EBANK-BOT/chatStream?query=...&conversationId=...` | Streamed assistant answer |

### Direct service APIs

**customer-service** (`http://localhost:8056`)

```http
GET    /customers
GET    /customers/{id}
POST   /customers
```

Example body:

```json
{
  "name": "Sami",
  "email": "Sami@gmail.com"
}
```

**ebank-service** (`http://localhost:8057`)

```http
GET    /accounts
GET    /accounts/{id}
POST   /accounts
```

Example body:

```json
{
  "balance": 2500.00,
  "type": "SAVING-ACCOUNT",
  "customerId": 1
}
```

The service generates the `id` (UUID) and `createdAt`, then validates the customer through Feign.

**ebank-bot** (`http://localhost:8058`)

```http
GET /chat?query=Bonjour&conversationId=1
GET /chatStream?query=Bonjour&conversationId=1
```

The system prompt is in French, so the assistant answers in French by default.

### Operational endpoints

| Service | Health | Swagger UI | OpenAPI |
|---|---|---|---|
| customer-service | `:8056/actuator/health` | `:8056/swagger-ui/index.html` | `:8056/v3/api-docs` |
| ebank-service | `:8057/actuator/health` | `:8057/swagger-ui/index.html` | `:8057/v3/api-docs` |
| gateway-service | `:9999/actuator/health` | — | — |
| discovery-service | `:8761/actuator/health` | — | — |
| ebank-bot | `:8058/actuator/health` | `:8058/swagger-ui/index.html` | `:8058/v3/api-docs` |

Additional tools:

- **Eureka dashboard:** http://localhost:8761
- **H2 console (accounts DB):** http://localhost:8057/h2-console
  - JDBC URL: `jdbc:h2:mem:accounts-db`
  - User: `sa`, empty password

---

## 🤖 AI assistant and MCP tools

`customer-service` and `ebank-service` each run an **MCP server** with the Streamable HTTP transport:

```properties
spring.ai.mcp.server.protocol=streamable
```

`ebank-bot` acts as an **MCP client** connected to both servers:

```properties
spring.ai.mcp.client.streamable-http.connections.customer.url=http://localhost:8056/mcp
spring.ai.mcp.client.streamable-http.connections.ebank.url=http://localhost:8057/mcp
```

### Exposed MCP tools

| Server | Tool | Description |
|---|---|---|
| customer-service | `GetAllCustomers` | List all customers |
| customer-service | `FindCustomerById` | Find a customer by ID |
| customer-service | `SaveCustomer` | Create a customer |
| ebank-service | `GetAllBankAccounts` | List all bank accounts |
| ebank-service | `GetBankAccountById` | Find an account by ID (with customer) |
| ebank-service | `save` | Create a bank account |

Verified `tools/list` response:

```text
customer-service → FindCustomerById, GetAllCustomers, SaveCustomer
ebank-service    → GetAllBankAccounts, GetBankAccountById, save
```

The bot combines these tools with `MessageChatMemoryAdvisor`, so conversations are kept per `conversationId` (or per Discord channel).

---

## 🖥 Frontend

The Angular 21 application lives in `angular-front/` and contains two pages:

### Accounts page — `/accounts`

- Calls the gateway at `http://localhost:9999/EBANK-SERVICE/accounts`.
- Displays ID, balance, creation date, type and customer ID.
- Shows a Bootstrap spinner while requests are in flight.
- Renders a friendly error state when the API call fails.

### Chatbot page — `/bot-ui`

- Sends the prompt to `http://localhost:9999/EBANK-BOT/chatStream`.
- Uses HTTP download-progress events to display the answer as it streams in.
- Renders Markdown responses with `ngx-markdown`.
- Reuses the global loading spinner via `loadingInterceptorInterceptor`.

> The app root `/` has no redirect route, so open `/accounts` or `/bot-ui` directly.

---

## 🚀 Getting started

### Prerequisites

- **JDK 21+** (tested with JDK 24)
- **Maven 3.9+** (Maven Wrapper is included in each service)
- **Node.js 20+** and **npm** (tested with npm 11)
- Optional, for the AI bot: an **OpenAI API key** and a **Discord bot token**

> Each service is an independent Maven project. The root `pom.xml` does **not** aggregate the modules, so start them from their own directories.

### 1. Start the services in this order

**Terminal 1 — discovery**

```bash
cd discovery-service
./mvnw spring-boot:run
```

**Terminal 2 — customers**

```bash
cd customer-service
./mvnw spring-boot:run
```

**Terminal 3 — accounts**

```bash
cd ebank-service
./mvnw spring-boot:run
```

**Terminal 4 — gateway**

```bash
cd gateway-service
./mvnw spring-boot:run
```

**Terminal 5 — AI bot (optional)**

```bash
cd ebank-bot

# macOS / Linux
export SPRING_AI_OPENAI_API_KEY="sk-..."
export DISCORD_TOKEN="..."

# Windows PowerShell
$env:SPRING_AI_OPENAI_API_KEY="sk-..."
$env:DISCORD_TOKEN="..."

./mvnw spring-boot:run
```

On Windows `cmd`/PowerShell use `mvnw.cmd` instead of `./mvnw`.

**Terminal 6 — frontend**

```bash
cd angular-front
npm install
npm start
```

Open:

- Accounts UI: http://localhost:4200/accounts
- Chatbot UI: http://localhost:4200/bot-ui
- Eureka dashboard: http://localhost:8761
- Swagger UI: http://localhost:8056/swagger-ui/index.html and http://localhost:8057/swagger-ui/index.html

### 2. Or build runnable JARs

```bash
cd customer-service
./mvnw -DskipTests package

java -jar target/customer-service-0.0.1-SNAPSHOT.jar
```

Repeat for each service. Each module produces `target/<service>-0.0.1-SNAPSHOT.jar`.

---

## 🌱 Seeded demo data

On startup:

- `customer-service` inserts **3 customers**:
  - Sami — `Sami@gmail.com`
  - Mohammed — `Mohammed@gmail.com`
  - yasser — `yasser@gmail.com`
- `ebank-service` creates **15 bank accounts** (5 per customer) with random balances between 1000 and 7000 and random types:
  - `CURRENT-ACCOUNT`
  - `SAVING-ACCOUNT`

Both databases are in-memory H2, so the data is recreated every time the services restart.

---

## 🔍 Verification performed

### Health checks

```bash
$ curl -s http://localhost:8761/actuator/health
{"groups":["liveness","readiness"],"status":"UP"}
```

The same `UP` response was returned by `customer-service` (`:8056`), `ebank-service` (`:8057`) and `gateway-service` (`:9999`).

### Service discovery

```text
CUSTOMER-SERVICE: UP@8056
EBANK-SERVICE:    UP@8057
GATEWAY-SERVICE:  UP@9999
```

### REST APIs

```bash
$ curl -s http://localhost:8056/customers
[
  {"id":1,"name":"Sami","email":"Sami@gmail.com"},
  {"id":2,"name":"Mohammed","email":"Mohammed@gmail.com"},
  {"id":3,"name":"yasser","email":"yasser@gmail.com"}
]
```

```bash
$ curl -s http://localhost:9999/EBANK-SERVICE/accounts
# → 200 OK, 15 seeded accounts
```

### Gateway routing

```bash
$ curl -s http://localhost:9999/CUSTOMER-SERVICE/customers/1
{"id":1,"name":"Sami","email":"Sami@gmail.com"}
```

```bash
$ curl -s http://localhost:9999/EBANK-SERVICE/accounts/<id>
{
  "id": "<uuid>",
  "createdAt": "2026-12-15T09:20:48.059Z",
  "balance": 6089.468236848403,
  "type": "SAVING-ACCOUNT",
  "customerId": 1,
  "customer": {
    "id": 1,
    "name": "Sami",
    "email": "Sami@gmail.com"
  }
}
```

The embedded `customer` object proves the **Feign + Eureka** inter-service call is working.

### CORS preflight

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET
Access-Control-Allow-Headers: content-type
```

Verified with `Origin: http://localhost:4200` against the gateway.

### MCP servers

A JSON-RPC `initialize` + `tools/list` request to both `/mcp` endpoints returned the tools listed in the section above.

### Angular build and dev server

```text
Application bundle generation complete. [14.400 seconds]
Initial total: 740.45 kB (147.00 kB estimated transfer)
```

```bash
$ curl -I http://localhost:4200/
HTTP/1.1 200 OK
```

> The production build reports a **warning** that the initial bundle exceeds the configured 500 kB warning budget. The build still succeeds.

---

## 🧪 Tests

| Module | Command | Result |
|---|---|---|
| `ebank-ms-app` (root) | `./mvnw test` | ✅ 1/1 |
| `discovery-service` | `./mvnw test` | ✅ 1/1 |
| `customer-service` | `./mvnw test` | ✅ 1/1 |
| `ebank-service` | `./mvnw test` | ✅ 1/1 |
| `gateway-service` | `./mvnw test` | ✅ 1/1 |
| `ebank-bot` | `./mvnw test` | ⚠️ context test blocked at Discord login (local TLS trust issue) |
| `angular-front` | `npm run build` | ✅ build succeeds |
| `angular-front` | `npm test` | ⚠️ scaffold specs need updating |

The backend tests are standard `@SpringBootTest` context-load tests.

The bot's context test fails on this machine because JDA cannot validate Discord's TLS certificate (`PKIX path building failed`). The application itself compiled, and both MCP clients connected successfully before the Discord login step.

The Angular unit specs are the generated scaffolding and need refreshing (for example, `loading.spec.ts` imports `Loading` while the service is named `LoadingService`). This does not affect `ng build` or runtime behavior.

---

## 🔐 Configuration and secrets

Runtime configuration lives in each module's `src/main/resources/application.properties`.

The bot reads these values:

```properties
spring.ai.openai.chat.model=gpt-4o
discord.token=${DISCORD_TOKEN}
spring.ai.openai.api-key=${SPRING_AI_OPENAI_API_KEY}
```

**Before publishing this repository:**

1. **Rotate the OpenAI API key and the Discord bot token** that were used during development.
2. Remove them from `ebank-bot/src/main/resources/application.properties`.
3. Purge them from Git history if they were committed (`git filter-repo`, BFG Repo-Cleaner, or a fresh repository).
4. Keep secrets in environment variables or a local untracked `.env`/properties file.

Environment-variable overrides work without code changes thanks to Spring Boot relaxed binding:

```bash
export SPRING_AI_OPENAI_API_KEY="sk-..."
export DISCORD_TOKEN="..."
```

---

## 📁 Project structure

```text
ebank-ms-app/
├── discovery-service/            # Eureka server                       :8761
│   └── src/main/java/com/hallabi/discoveryservice/
├── customer-service/             # Customers + MCP server              :8056
│   └── src/main/java/com/hallabi/customerservice/
│       ├── controllers/          # CustomerRestController
│       ├── entities/             # Customer
│       ├── repository/           # CustomerRepository
│       └── service/              # CustomerService (@McpTool methods)
├── ebank-service/                # Accounts + Feign + MCP server       :8057
│   └── src/main/java/com/hallabi/ebankservice/
│       ├── controllers/          # EbankRestController
│       ├── entities/             # BankAccount
│       ├── feign/                # CustomerRestClient + fallback
│       ├── model/                # Customer DTO
│       ├── repository/           # BankAccountRepository
│       └── service/              # EbankService (@McpTool methods)
├── gateway-service/              # Spring Cloud Gateway                :9999
│   └── src/main/java/com/hallabi/gatewayservice/
├── ebank-bot/                    # AI assistant + Discord              :8058
│   └── src/main/java/com/hallabi/ebankbot/
│       ├── agents/               # EbankAiAgent (ChatClient + memory)
│       ├── controllers/          # /chat and /chatStream
│       ├── discord/              # DiscordBot listener
│       └── telegram/             # Placeholder for a future Telegram bot
├── angular-front/                # Angular 21 SPA                      :4200
│   └── src/app/
│       ├── accounts/             # Accounts table
│       ├── bot-ui/               # Streaming chatbot UI
│       ├── interceptors/         # Global loading interceptor
│       ├── model/                # Account + request-state models
│       └── services/             # LoadingService (signals)
├── docs/
│   └── screenshots/              # Screenshots used in this README
└── src/                          # Standalone generated "ebank-ms-app" module (unused)
```

---

