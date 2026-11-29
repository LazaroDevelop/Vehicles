# 🚗 Vehicle API

[![CI/CD](https://github.com/LazaroDevelop/Vehicles/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/LazaroDevelop/Vehicles/actions/workflows/ci-cd.yml)

**Description**
A RESTful API for registering and managing vehicle operations, built with Java 21 and Spring Boot 3.4.5.

---

### 📋 Technologies

* **Language & Framework:** Java 21, Spring Boot 3.4.5
* **Databases:** PostgreSQL (production), H2 (in-memory for tests)
* **Persistence:** Spring Data JPA
* **Caching:** Caffeine Cache
* **API Style:** Spring HATEOAS
* **Mapping:** MapStruct
* **Annotations:** JetBrains (`@NotNull`, `@Nullable`, etc.)
* **Native Image:** GraalVM for optimized, low-footprint builds
* **Documentation:** Swagger/OpenAPI v3
* **Containerization:** Docker, Docker Compose

---

### 🚀 Getting Started

#### Prerequisites

* Java 21
* GraalVM (for native-image builds)
* Docker & Docker Compose
* Maven

#### Clone the Repository

```bash
[git clone https://github.com/yourusername/vehicle-api.git
cd vehicle-api](https://github.com/LazaroDevelop/Vehicles)
```

#### Configuration

Copy `application.yml.example` to `application.yml` and adjust database credentials:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/vehicles_db
    username: postgres
    password: yourpassword
  jpa:
    hibernate:
      ddl-auto: update
```

#### Running with Docker Compose

```bash
docker compose --profile app up --build
```

This builds the API image and starts it along with a PostgreSQL container. Without `--profile app` only PostgreSQL starts (this is what `mvn spring-boot:run` does automatically through Spring Boot's Docker Compose support).

---

### 🗄️ Database

* **PostgreSQL**: Used in production and via Docker Compose
* **H2**: In-memory DB for fast local testing

Scripts are automatically run at startup to initialize schemas and sample data.

---

### 🛠️ Caching

Caffeine cache is configured to cache frequent queries for improved performance. Default TTL and maximum size can be customized in `application.yml`.

---

### 🌐 HATEOAS

All resource responses include HATEOAS links to navigate through API resources.

---

### 🔄 Mapping

MapStruct is used to map between Entity and DTO classes for cleaner, boilerplate-free code.

---

### 🏎️ GraalVM Native Image

To build a native executable:

```bash
mvn -Pnative clean package
```

Run via:

```bash
./target/vehicle-api
```

---

### 📄 API Documentation (Swagger)

Access the Swagger UI at `http://localhost:8082/swagger-ui.html`.

Placeholder for Swagger UI screenshot:

![Swagger UI](docs/swagger-screenshot.png)

---

### 🐳 Docker

The `Dockerfile` is a multi-stage build:

1. **build** – `maven:3.9-eclipse-temurin-21` resolves dependencies (cached), packages the jar and splits it into Spring Boot layers.
2. **runtime** – `eclipse-temurin:21-jre-alpine`, runs as a non-root user and copies only the extracted layers.

No local Java or Maven is required to build the image:

```bash
docker build -t vehicle-api-service:local .
docker run -p 8082:8082 -e DB_HOST=<host> -e DB_PORT=5432 vehicle-api-service:local
```

JVM options can be passed through `JAVA_OPTS`.

---

### 🔁 CI/CD (GitHub Actions)

Workflow: `.github/workflows/ci-cd.yml`

| Trigger | Build & test | Docker image | Pushed tags |
|---|---|---|---|
| Pull request to `main` / `develop` | ✅ | build only | – |
| Push to `feature/**`, `release/**`, `hotfix/**` | ✅ | build only | – |
| Push to `develop` | ✅ | build + push | `develop`, `sha-<commit>` |
| Push to `main` | ✅ | build + push | `latest`, `sha-<commit>` |
| Tag `vX.Y.Z` | ✅ | build + push | `X.Y.Z`, `X.Y`, `sha-<commit>` |

Pushed images are multi-arch (`linux/amd64`, `linux/arm64`) and published to `docker.io/<DOCKERHUB_USERNAME>/vehicle-api-service`.

**Required repository settings** (Settings → Secrets and variables → Actions):

* `DOCKERHUB_USERNAME` – your Docker Hub user/namespace (as a variable or a secret)
* Secret `DOCKERHUB_TOKEN` – a Docker Hub access token with *Read & Write* scope

---

### 🌿 Branching (GitFlow)

* `main` – released code; every merge is deployed as `latest`.
* `develop` – integration branch.
* `feature/*` – branched from `develop`, merged back via pull request.
* `release/*` – branched from `develop`, merged into `main` **and** `develop`, then tagged `vX.Y.Z`.
* `hotfix/*` – branched from `main`, merged into `main` **and** `develop`.

---

### ⚙️ Usage

Once the application is up, you can perform standard CRUD operations on `/api/v1/vehicles`:

* `GET /api/vehicles/all` - List all vehicles
* `GET /api/vehicles/{id}` - Get vehicle by ID
* `POST /api/vehicles/create` - Create new vehicle
* `PUT /api/vehicles/update/{id}` - Update existing vehicle
* `DELETE /api/vehicles/delete/{id}` - Remove a vehicle

---

### 🤝 Contributing

Contributions are welcome! Please open issues and pull requests.
