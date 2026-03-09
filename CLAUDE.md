# CLAUDE.md — Netflix Conductor

This file provides guidance for AI assistants working in this repository.

## Project Overview

Netflix Conductor is a production-grade, distributed workflow orchestration engine. It allows defining workflows as JSON metadata and orchestrating microservice tasks across complex business processes.

- **License:** Apache 2.0
- **Language:** Java 11 (server), Java 8 (client libraries), React (UI), Go/Python (polyglot clients)
- **Framework:** Spring Boot 2.3.12
- **Build system:** Gradle (multi-module, 24 submodules)

---

## Repository Structure

```
conductor/
├── annotations/            # Custom annotation support
├── annotations-processor/  # Annotation processing
├── common/                 # Shared models, utilities, validation
├── core/                   # Workflow execution engine (WorkflowExecutor, services)
├── rest/                   # REST API controllers (Spring MVC)
├── server/                 # Spring Boot entry point (com.netflix.conductor.Conductor)
├── client/                 # Java client library (Java 8 target)
├── client-spring/          # Spring Boot client auto-configuration
├── contribs/               # Optional integrations: SQS, AMQP, Kafka, NATS
│
├── cassandra-persistence/  # Cassandra DAO implementations
├── redis-persistence/      # Redis/Dynomite DAO implementations
├── mysql-persistence/      # MySQL DAO + Flyway migrations
├── postgres-persistence/   # PostgreSQL DAO + Flyway migrations
├── es6-persistence/        # Elasticsearch 6.x indexing
├── es7-persistence/        # Elasticsearch 7.x indexing
├── azureblob-storage/      # Azure Blob external payload storage
│
├── redis-lock/             # Redis-based distributed locking
├── zookeeper-lock/         # Zookeeper-based distributed locking
├── redis-concurrency-limit/# Rate limiting via Redis
│
├── grpc/                   # Protobuf definitions (.proto files)
├── grpc-server/            # gRPC server implementation
├── grpc-client/            # gRPC client
│
├── polyglot-clients/
│   ├── go/                 # Go client
│   ├── gogrpc/             # Go gRPC client
│   └── python/             # Python client
│
├── ui/                     # React dashboard (Create React App, Material-UI 4.x)
├── docker/                 # Docker Compose configurations
├── test-harness/           # Integration tests
├── docs/                   # Documentation
│
├── build.gradle            # Root Gradle build
├── settings.gradle         # Module declarations
└── dependencies.gradle     # Centralized dependency version management
```

### Module naming

In `settings.gradle`, all subproject names are prefixed with `conductor-` at build time:
```groovy
rootProject.children.each { it.name = "conductor-${it.name}" }
```
So `core` becomes artifact `conductor-core`, `rest` becomes `conductor-rest`, etc.

---

## Key Packages

| Package | Purpose |
|---|---|
| `com.netflix.conductor.common.model` | Core data models (Workflow, Task, etc.) |
| `com.netflix.conductor.common.metadata` | Definition models (WorkflowDef, TaskDef) |
| `com.netflix.conductor.core.execution` | WorkflowExecutor — central orchestration |
| `com.netflix.conductor.core.service` | Service interfaces and implementations |
| `com.netflix.conductor.dao` | DAO interfaces (pluggable backends) |
| `com.netflix.conductor.rest.controllers` | REST controllers (`*Resource` naming) |

### Naming conventions

- Service interfaces: `WorkflowService`, `TaskService`, `MetadataService`
- Service implementations: `WorkflowServiceImpl`, `TaskServiceImpl`
- REST controllers: `WorkflowResource`, `TaskResource`, `MetadataResource`
- DAO abstractions reside in `core`; implementations live in persistence modules

---

## Build Commands

```bash
# Full build (runs tests)
./gradlew build

# Build without tests
./gradlew build -x test

# Run development server (in-memory DB, no ES)
./gradlew bootRun

# Run tests only
./gradlew test

# Run tests, skip contribs (matches CI behaviour)
./gradlew test -x :conductor-contribs:test

# Build production JAR
./gradlew :conductor-server:bootJar

# Generate test report
./gradlew testReport
```

---

## Running the Full Stack

### Docker Compose (recommended for local development)

```bash
cd docker
docker-compose build
docker-compose up
```

| Service | URL |
|---|---|
| Conductor API | http://localhost:8080 |
| Conductor UI | http://localhost:5000 |
| Elasticsearch | http://localhost:9200 |

Alternative compositions:
- `docker-compose-postgres.yaml` — PostgreSQL persistence
- `docker-compose-dynomite.yaml` — Dynomite (Redis-compatible)
- `docker-compose-prometheus.yaml` — Prometheus metrics
- `grpc/docker-compose.yaml` — gRPC server

### UI development

```bash
cd ui
yarn install
yarn start   # http://localhost:5000
```

---

## Configuration

The server is configured via `server/src/main/resources/application.properties`. The full set of options can be overridden externally:

```bash
# Point to an external config file at runtime
-DCONDUCTOR_CONFIG_FILE=/path/to/config.properties
```

Key configuration properties:

```properties
# Persistence backend: memory | redis | cassandra | mysql | postgres
conductor.db.type=memory

# Redis (when using redis backend)
conductor.redis.hosts=host:port:rack

# Elasticsearch indexing (disable for minimal setup)
conductor.indexing.enabled=false
conductor.elasticsearch.url=localhost:9200
conductor.elasticsearch.version=6   # or 7

# Distributed locking
conductor.workflow-execution-lock.type=noop_lock   # redis_lock | zookeeper_lock

# Event queues
conductor.default-event-queue.type=sqs   # amqp | nats
```

---

## Testing

Tests use JUnit 5 (Jupiter). Test sources are under `src/test/java` in each module.

```bash
./gradlew test                               # All tests
./gradlew :conductor-core:test               # Single module
./gradlew test -x :conductor-contribs:test   # Skip contribs (CI default)
```

Testing infrastructure:
- **Embedded Redis** (`revEmbeddedRedis = 0.6`) for Redis-backed tests
- **Testcontainers** (`1.15.3`) for database integration tests
- **Mockito / PowerMock** for unit testing
- **Spock** for Groovy-based specs (where used)

Docker must be running on the test host for some integration tests.

---

## REST API

Base path: `/api/`

| Resource | Base path | Key operations |
|---|---|---|
| Workflows | `/workflow` | start, terminate, get, list, pause, resume, restart, retry |
| Tasks | `/tasks` | poll, update, search, log |
| Metadata | `/metadata` | CRUD for WorkflowDef, TaskDef, EventHandler |
| Events | `/events` | publish, list event handlers |
| Admin | `/admin` | server stats, queue info |
| Health | `/health` | liveness check |

Swagger UI / OpenAPI docs: `/api-docs`

---

## gRPC API

Proto definitions live in `grpc/src/main/proto/grpc/`:
- `workflow_service.proto`
- `task_service.proto`
- `metadata_service.proto`
- `event_service.proto`
- `search.proto`

The gRPC server (`grpc-server` module) runs alongside the REST API.

---

## Persistence Architecture

All persistence backends implement the same DAO interfaces defined in `core`. The active backend is selected at runtime via `conductor.db.type`.

| Module | Backend |
|---|---|
| `redis-persistence` | Redis / Dynomite (default) |
| `cassandra-persistence` | Apache Cassandra |
| `mysql-persistence` | MySQL (Flyway migrations V1–V8) |
| `postgres-persistence` | PostgreSQL (Flyway migrations) |
| `es6-persistence` | Elasticsearch 6.x (search/index only) |
| `es7-persistence` | Elasticsearch 7.x (search/index only) |
| `azureblob-storage` | Azure Blob (external payload storage) |

Elasticsearch is used only for indexing/search, not for primary workflow state.

---

## Messaging / Event Queues

Optional event queue backends in the `contribs` module:
- SQS (Amazon)
- AMQP / RabbitMQ
- Apache Kafka
- NATS Streaming
- Dyno-Queues (Redis-backed, default)

Selected via `conductor.default-event-queue.type`.

---

## UI (React Dashboard)

Located in `ui/`. Built with Create React App.

```
ui/src/
├── components/          # Reusable UI components (diagram, definitionList, etc.)
├── pages/               # Route-level pages (execution, executions, definition, etc.)
├── utils/               # Helpers
├── plugins/             # Customization hooks
│   ├── fetch.js         # API client wrapper
│   ├── env.js           # Runtime environment config
│   ├── AppLogo.jsx
│   └── AppBarModules.jsx
└── theme/               # Material-UI theme
```

Stack: React 16.8+, Material-UI 4.x, styled-components, D3/dagre-d3, react-query 3.x, react-router 5.x.

UI reads `WF_SERVER` env var to locate the backend API (defaults to same host).

---

## CI/CD (GitHub Actions)

Workflows in `.github/workflows/`:

| File | Trigger | Purpose |
|---|---|---|
| `ci.yml` | push / PR | Full build, JDK 11, SonarCloud analysis |
| `publish.yml` | merge to main | Publish to Netflix OSS |
| `release_draft.yml` | tag | Auto-draft release notes |
| `stale.yml` | scheduled | Stale issue management |
| `update-gradle-wrapper.yml` | scheduled | Gradle wrapper updates |

CI skips `conductor-contribs:test` by default. SonarCloud analysis runs on main branch builds.

---

## Code Conventions

- **All source files** must include the Apache 2.0 license header (required for contributions).
- **Java source/target:** 11 for server modules, 8 for `client` and `client-spring`.
- **Logback is excluded globally** — Log4j 2.17.0+ is used instead (Log4Shell-safe).
- **Javadoc generation is disabled** globally in `build.gradle`.
- **Dependency versions** are centralised in `dependencies.gradle`. Always update there, not in individual module `build.gradle` files.
- **Group ID:** `com.netflix.conductor` for all published artifacts.

---

## Common Development Workflows

### Adding a new REST endpoint

1. Add the method to the appropriate interface in `core/service/`.
2. Implement in the corresponding `*ServiceImpl`.
3. Expose via the matching `*Resource` controller in `rest/controllers/`.

### Adding a new persistence backend

1. Create a new Gradle module (e.g., `mynewdb-persistence`).
2. Implement all DAO interfaces from `conductor-core`.
3. Add a Spring Boot auto-configuration class.
4. Register the module in `settings.gradle` and `server/build.gradle`.

### Adding a new task system worker (client side)

Use the `conductor-client` library. Implement `Worker` and register with `TaskRunnerConfigurer`.

### Modifying workflow definitions

Workflow and task definitions are JSON metadata stored in the database at runtime. Changes are made via the REST API (`/api/metadata`) or the UI, not by modifying source code.

---

## Prerequisites

| Tool | Version | Used for |
|---|---|---|
| JDK | 11+ | Building and running the server |
| Node.js | 14+ | UI development |
| yarn | latest | UI package management |
| Docker | any recent | Integration tests, local stack |
| Gradle | via wrapper | Build (use `./gradlew`, not system `gradle`) |

Always use the Gradle wrapper (`./gradlew`) — never a system-installed `gradle` — to ensure consistent build behaviour.
