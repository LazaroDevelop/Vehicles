# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Spring Boot 3.4 / Java 21 REST service managing a vehicle inventory (diesel, gasoline, electrical vehicles). Maven build — there is **no Maven wrapper**, so use a locally installed `mvn`.

## Commands

```powershell
mvn clean package                 # build + run tests, produces target/vehicle-api-service-1.0.0.jar
mvn clean package -DskipTests     # build jar only
mvn test                          # all tests
mvn test -Dtest=CacheIntegrationTest                         # single test class
mvn test -Dtest="InventoryControllerEnd2EndTest#methodName"  # single test method
mvn spring-boot:run               # run locally (port 8082)
```

- Running the app: `spring-boot-docker-compose` is on the classpath, so `spring-boot:run` auto-starts the Postgres service from `docker-compose.yaml` (host port 8081 → 5432, data persisted in `./data/`) and wires the datasource to it. Docker must be running. Otherwise the datasource falls back to `DB_HOST`/`DB_PORT`/`DB_NAME`/`DB_USER`/`DB_PASSWORD` env vars (defaults in `src/main/resources/application.yml`).
- Docker image: `Dockerfile` is multi-stage (Maven build → layered Spring Boot jar → `eclipse-temurin:21-jre-alpine`, non-root), so `docker build .` needs no local build. The containerized API is in `docker-compose.yaml` behind the `app` profile (`docker compose --profile app up --build`), so `spring-boot:run` only starts Postgres.
- CI/CD: `.github/workflows/ci-cd.yml` runs `mvn verify` on every push/PR, then builds the image; it pushes to Docker Hub only for `develop` (`develop` tag), `main` (`latest`) and `vX.Y.Z` tags. Needs `DOCKERHUB_USERNAME` (repo variable or secret) and secret `DOCKERHUB_TOKEN`; a pre-login step fails with a clear error if either is missing.
- Branching is GitFlow: `feature/*` off `develop`; `develop` → `main` via PR; back-merge `main` into `develop` after anything lands on `main` directly.
- Swagger UI (springdoc): `http://localhost:8082/swagger-ui.html`.
- Tests run with `@ActiveProfiles("test")`, which switches to in-memory H2 (`src/test/resources/application-test.yml`) — no Postgres needed for tests.

## Architecture

Single-module layered app under `net.space.developer.vehicleapiservice`: `controller` → `service` → `repository`, with `domain` (JPA entities), `model` (API DTOs), `mapper` (MapStruct), and `common` (assemblers, exception advice, constants, serializer).

**Vehicle polymorphism is the core concept and spans every layer — keep these three in sync when adding a vehicle type or field:**
- **Entities** (`domain/`): abstract `Vehicle` with `SINGLE_TABLE` inheritance; subclasses `DieselVehicle`, `GasolineVehicle`, `ElectricalVehicle` distinguished by a `_type` discriminator column (`_diesel` / `_gasoline` / `_electrical`).
- **DTOs** (`model/`): abstract `VehicleModel` uses Jackson `@JsonTypeInfo` / `@JsonSubTypes` on the same `_type` property with the same values, so request bodies to `/create` and `/update/{id}` must include `"_type"`. Each type also has a `*RegisterInfo` DTO used by the `/registration` summary.
- **Mapping**: `VehicleMapper` (MapStruct, `componentModel = "spring"`, compiled with Lombok via `lombok-mapstruct-binding`) converts entity ↔ model per subtype. `InventoryServiceImpl` dispatches with `switch` pattern matching on the concrete type; the `*RegisterInfo` mappings are hand-written private methods in the service.
- `VehicleType` enum is derived from each entity's abstract `getVehicleType()`, not stored.

**Other cross-cutting details:**
- All endpoints live in `InventoryController` under `API_BASE_URL = /api/v1/vehicles` and return Spring HATEOAS `EntityModel`/`CollectionModel`/`PagedModel`, built by the assemblers in `common/assembler/`.
- Paginated endpoints take `page`, `size`, and optional repeatable `sort` params (e.g. `sort=id,desc`).
- Electrical → gasoline "conversion" (`POST /convert/{id}`) is a flag on `ElectricalVehicle` (`reconverted` + `fuelTypePostConversion` element collection), not a type change. `ElectricalRegisterInfo` uses the custom `ConverterSerializer` to shape its JSON depending on that flag.
- Caching: Caffeine via `CacheConfig` (max 500 entries, 10 min expire-after-write). Cache names `vehicles`, `vehicle`, `vehicle-registration` are declared in `application.yml` and referenced through constants in `ApplicationConstants`; `@Cacheable`/`@CachePut`/`@CacheEvict` are on `InventoryServiceImpl` methods.
- Table/column names, discriminator values, and native/JPQL queries (`InventoryRepository.findAllWithPerformance`) come from `common/constants/ApplicationConstants` and `SQLConstants` — change them there rather than inlining strings.
- Errors: custom exceptions in `common/exceptions/custom_exceptions` are mapped to `ErrorMessage` responses by `InventoryAdvice` (`@RestControllerAdvice`).
- Schema is managed by Hibernate `ddl-auto: update` (dev) / `create-drop` (test); there are no migrations.

## Tests

- `end2end/InventoryControllerEnd2EndTest`: full `@SpringBootTest` + MockMvc with `InventoryService` replaced by `@MockitoBean`.
- `integration/DatabaseIntegrationTest`: `@DataJpaTest` slice against H2.
- `integration/CacheIntegrationTest`: `@SpringBootTest` checking the Caffeine `CacheManager`.
