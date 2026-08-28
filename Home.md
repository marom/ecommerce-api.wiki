# ecommerce-api

A small REST API for an e-commerce catalog and ordering flow — products,
categories, customers, orders, payments, and product reviews.

- **Repository:** https://github.com/marom/ecommerce-api
- **Container image:** `ghcr.io/marom/ecommerce-api`

---

## Stack

| | |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1.0 (Web MVC, Data JPA, Validation, Actuator) |
| Build | Maven (`./mvnw`) |
| Database | MySQL 8.4 (`ddl-auto=validate` — schema owned by `db/schema.sql`) |
| API docs | springdoc-openapi (Swagger UI) |
| CI | GitHub Actions — test on Java 21, publish image to GHCR on push to the default branch |

## Package layout

```
com.marom.ecommerce.api
  controller/   thin REST controllers — DTOs in/out only, no entities
  service/      business logic, @Transactional boundaries
  repository/   Spring Data JPA repositories
  entity/       JPA entities
  dto/          request/response payloads
  exception/    custom exceptions + GlobalExceptionHandler
  config/       app configuration
```

## Running

### Docker Compose (api + MySQL)

```bash
cp .env.example .env         # set MYSQL_ROOT_PASSWORD; keep MYSQL_DATABASE=ecommerce_db
docker compose up -d --build
```

- API on <http://localhost:8080>, MySQL on host port **3307**.
- MySQL loads `db/schema.sql` on first start; data persists in the `mysql-data` volume.
- The API container starts only after MySQL passes its health check.
- Secrets live in `.env` (gitignored); the compose file holds only `${VAR}` references.

### Local (own MySQL)

```bash
mysql -u root < db/schema.sql
./mvnw spring-boot:run
```

Any property can be overridden with an env var, e.g. `SPRING_DATASOURCE_URL`,
`SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`.

## API overview

Base path `/api/v1`, JSON in/out.

| Method | Path | Description |
|---|---|---|
| `GET` / `POST` | `/api/v1/products` | List / create products |
| `GET` / `PUT` / `DELETE` | `/api/v1/products/{id}` | Get / update / delete a product |
| `GET` / `POST` | `/api/v1/categories` | List / create categories |
| `GET` / `PUT` / `DELETE` | `/api/v1/categories/{id}` | Get / update / delete a category |
| `GET` / `POST` | `/api/v1/customers` | List / create customers |
| `GET` / `PUT` / `DELETE` | `/api/v1/customers/{id}` | Get / update / delete a customer |
| `GET` / `POST` | `/api/v1/orders` | List / place orders |
| `GET` | `/api/v1/orders/{id}` | Get an order |
| `PUT` | `/api/v1/orders/{id}/status` | Change order status |
| `GET` | `/api/v1/payments/{id}` | Get a payment |
| `PUT` | `/api/v1/payments/{id}/complete` | Mark a payment complete |
| `GET` / `POST` | `/api/v1/products/{productId}/reviews` | List / post reviews (one per customer per product) |

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- OpenAPI JSON: <http://localhost:8080/v3/api-docs>
- Health: <http://localhost:8080/actuator/health>

### Error responses

All errors return an `ErrorResponse` JSON body via `GlobalExceptionHandler`:

| Condition | Status |
|---|---|
| Bean-validation failure | `400 Bad Request` (lists field errors) |
| `ResourceNotFoundException` | `404 Not Found` |
| `BusinessRuleException` | `422 Unprocessable Entity` |
| `DuplicateResourceException` | `409 Conflict` |
| `AccessDeniedException` | `403 Forbidden` |

## Tests

```bash
./mvnw test
```

JUnit 5 + Mockito + AssertJ; controllers covered with `@WebMvcTest` slices.
JaCoCo report at `target/site/jacoco/index.html`.

## Container image

Multi-stage `Dockerfile`: Temurin 21 JDK build → Temurin 21 JRE runtime, layered
jar, non-root user, health check against `/actuator/health`.

```bash
docker build -t ecommerce-api .
```

CI publishes `ghcr.io/marom/ecommerce-api:latest` and `:sha-<commit>` on every
push to the default branch.

## Conventions

- DTOs in controllers, never entities.
- Constructor injection via Lombok `@RequiredArgsConstructor` with `final` fields (no field injection).
- `BigDecimal` for money.
- All endpoints under `/api/v1/`.
