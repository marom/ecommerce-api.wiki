# ecommerce-api

A small REST API for an e-commerce catalog and ordering flow — products,
categories, customers, orders, payments, product reviews, and product pictures,
behind stateless JWT authentication.

- **Repository:** https://github.com/marom/ecommerce-api
- **Container image:** `ghcr.io/marom/ecommerce-api`

---

## Stack

| | |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1.0 (Web MVC, Data JPA, Validation, Actuator) |
| Security | Spring Security + OAuth2 Resource Server (stateless JWT, HS256) |
| Build | Maven (`./mvnw`) |
| Database | MySQL 8.4 (`ddl-auto=validate` — schema owned by `db/schema.sql`) |
| API docs | springdoc-openapi (Swagger UI) |
| CI | GitHub Actions — `./mvnw verify` against a real MySQL on Java 21, publish image to GHCR on push to the default branch |

## Package layout

```
com.marom.ecommerce.api
  controller/   thin REST controllers — DTOs in/out only, no entities
  service/      business logic, @Transactional boundaries
  repository/   Spring Data JPA repositories
  entity/       JPA entities
  dto/          request/response payloads
  exception/    custom exceptions + GlobalExceptionHandler
  config/       app configuration (SecurityConfig, CorsConfig, OpenApiConfig)
  security/     JWT issue/validate, current-user resolution, 401/403 handlers
```

Database files live outside the source tree:

```
db/schema.sql                authoritative schema — DDL only
db/example-data.sql          demo rows: reference data + demo accounts
db/load-example-pictures.sh  swap placeholder product images for real photos
```

## Running

### Docker Compose (api + MySQL)

```bash
cp .env.example .env         # set MYSQL_ROOT_PASSWORD; keep MYSQL_DATABASE=ecommerce_db
docker compose up -d --build
```

- API on <http://localhost:8080>, MySQL on host port **3307**.
- MySQL loads `db/schema.sql` then `db/example-data.sql` on first start; data
  persists in the `mysql-data` volume.
- The API container starts only after MySQL passes its health check.
- Secrets live in `.env` (gitignored); the compose file holds only `${VAR}` references.

### Local (own MySQL)

```bash
mysql -u root < db/schema.sql          # creates ecommerce_db + all tables
mysql -u root < db/example-data.sql    # loads demo rows + accounts
./mvnw spring-boot:run
```

`ddl-auto=validate` means Hibernate does **not** create tables — both files must be
loaded, and any new table or column has to be hand-added to `db/schema.sql`.

Any property can be overridden with an env var, e.g. `SPRING_DATASOURCE_URL`,
`SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `JWT_SECRET`.

## Authentication

Stateless JWT bearer tokens, HS256. `POST /api/v1/auth/login` returns
`{ "accessToken": "...", "tokenType": "Bearer", "expiresIn": 3600, "role": "...", "customerId": ... }`;
send it as `Authorization: Bearer <token>` on protected calls. In Swagger UI, click
**Authorize** and paste the token.

Signing uses `app.security.jwt.secret` — the default in `application.properties` is a
throwaway dev value, so **set `JWT_SECRET` (≥ 32 chars) in every real environment**.
`app.security.jwt.expiration-seconds` (default 3600) and `app.security.jwt.issuer` are
also configurable.

Seeded accounts (`db/example-data.sql`, **demo passwords — change before any real use**):

| Email | Password | Role | Linked customer |
|---|---|---|---|
| `admin@shop.example.com` | `admin123` | `ROLE_ADMIN` | — |
| `john.doe@example.com` | `password123` | `ROLE_CUSTOMER` | John Doe (id 1) |
| `jane.smith@example.com` | `password123` | `ROLE_CUSTOMER` | Jane Smith (id 2) |
| `ravi.kumar@example.com` | `password123` | `ROLE_CUSTOMER` | Ravi Kumar (id 3) |

`POST /api/v1/auth/register` creates a new `ROLE_CUSTOMER` account (with a linked
customer record) and returns a token.

Orders and reviews take **no** `customerId` in the request body — the customer is the
authenticated caller. A customer sees and manages only their own orders; admins see all.
Admin accounts have no linked customer, so they cannot place orders or post reviews.

## API overview

Base path `/api/v1`, JSON in/out.

| Method | Path | Access | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/login` | public | Obtain an access token |
| `POST` | `/api/v1/auth/register` | public | Register a customer, get a token |
| `GET` | `/api/v1/auth/me` | authenticated | Current user |
| `GET` | `/api/v1/products`, `/api/v1/products/{id}` | public | List / get products |
| `POST` `PUT` `DELETE` | `/api/v1/products{/id}` | `ROLE_ADMIN` | Create / update / delete a product |
| `GET` | `/api/v1/categories`, `/api/v1/categories/{id}` | public | List / get categories |
| `POST` `PUT` `DELETE` | `/api/v1/categories{/id}` | `ROLE_ADMIN` | Create / update / delete a category |
| `GET` `POST` `PUT` `DELETE` | `/api/v1/customers{/id}` | `ROLE_ADMIN` | Manage customers |
| `POST` | `/api/v1/orders` | `ROLE_CUSTOMER` | Place an order (as the caller) |
| `GET` | `/api/v1/orders` | authenticated | Own orders (customer) / all orders (admin) |
| `GET` | `/api/v1/orders/{id}` | authenticated | Own order (customer) / any (admin) |
| `PUT` | `/api/v1/orders/{id}/status` | `ROLE_ADMIN` | Change order status |
| `GET` | `/api/v1/payments/{id}` | `ROLE_ADMIN` | Get a payment |
| `PUT` | `/api/v1/payments/{id}/complete` | `ROLE_ADMIN` | Mark a payment complete |
| `GET` | `/api/v1/products/{productId}/reviews` | public | List reviews for a product |
| `POST` | `/api/v1/products/{productId}/reviews` | `ROLE_CUSTOMER` | Post a review (one per customer per product) |
| `GET` | `/api/v1/products/{productId}/pictures` | public | List a product's pictures |
| `GET` | `/api/v1/products/{productId}/pictures/{id}/content` | public | Download a picture's raw bytes |
| `POST` | `/api/v1/products/{productId}/pictures` | `ROLE_ADMIN` | Upload one or more pictures |
| `PUT` | `/api/v1/products/{productId}/pictures/{id}` | `ROLE_ADMIN` | Update alt text / display order |
| `DELETE` | `/api/v1/products/{productId}/pictures/{id}` | `ROLE_ADMIN` | Delete a picture |
| `GET` | `/api/v1/users` | `ROLE_ADMIN` | List user accounts |
| `PUT` | `/api/v1/users/{id}/role` | `ROLE_ADMIN` | Change a user's role |

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- OpenAPI JSON: <http://localhost:8080/v3/api-docs>
- Health: <http://localhost:8080/actuator/health>

### Product pictures

Image bytes live in the `product_pictures` table (`LONGBLOB`). Listing a product embeds
its picture metadata in `ProductResponse.pictures`, ordered by `displayOrder` (lowest
first = primary); the blob itself is never loaded for catalog reads — it is served only
by the `/content` endpoint.

Uploads are `multipart/form-data` with one or more `files` parts:

```bash
curl -X POST http://localhost:8080/api/v1/products/1/pictures \
  -H "Authorization: Bearer $TOKEN" \
  -F 'files=@front.jpg;type=image/jpeg' \
  -F 'files=@side.png;type=image/png'
```

| Rule | Violation |
|---|---|
| `image/jpeg`, `image/png`, `image/webp` only | `422` |
| Max 10 pictures per product | `422` |
| Max 5 MB per file, 30 MB per request | `413` |

`db/example-data.sql` seeds every product with 2-5 tiny placeholder images. To swap in
real, keyword-matched photos (loremflickr.com, picsum.photos as fallback), run the
loader against a live API:

```bash
./db/load-example-pictures.sh                                  # API on :8080
API_BASE=http://localhost:18080 ./db/load-example-pictures.sh  # or elsewhere
```

It is idempotent — each run clears a product's pictures and uploads a fresh set.

### Error responses

All errors return an `ErrorResponse` JSON body via `GlobalExceptionHandler`:

| Condition | Status |
|---|---|
| Bean-validation failure | `400 Bad Request` (lists field errors) |
| Missing / invalid / expired token, bad login credentials | `401 Unauthorized` |
| `AccessDeniedException` (app or Spring Security) | `403 Forbidden` |
| `ResourceNotFoundException` | `404 Not Found` |
| `DuplicateResourceException` | `409 Conflict` |
| Upload exceeds the multipart limit | `413 Payload Too Large` |
| `BusinessRuleException` | `422 Unprocessable Entity` |

401 and 403 raised inside the filter chain are rendered in the same shape by
`RestAuthenticationEntryPoint` / `RestAccessDeniedHandler`.

## Tests

```bash
./mvnw test      # unit + @WebMvcTest slices — no database needed
./mvnw verify    # the above plus SecurityEndToEndIT — needs a seeded MySQL
```

JUnit 5 + Mockito + AssertJ; controllers covered with `@WebMvcTest` slices.
`SecurityEndToEndIT` boots the full context against a real MySQL loaded from
`db/schema.sql` + `db/example-data.sql` and logs in with the seeded accounts.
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
- Business logic in the service layer; controllers stay thin.
- Schema changes go into `db/schema.sql` by hand — `ddl-auto=validate` never generates DDL.
