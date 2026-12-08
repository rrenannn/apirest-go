# Go Product REST API

A REST API for product CRUD operations, built with Go and Echo. It uses PostgreSQL for persistence, SQLC-generated database access, Docker Compose for local development, and Swagger UI for API documentation.

## Tech stack

- Go 1.23
- Echo
- PostgreSQL
- SQLC
- Docker and Docker Compose
- Swagger

## Architecture

The application separates HTTP controllers, use cases, database repositories, and SQLC-generated database code:

```text
cmd/main.go
internal/controller
internal/usecase
internal/repository
internal/db
db/queries.sql
docker/postgres/init.sql
```

## Run locally

Requirements: Docker with the Compose plugin.

Clone the repository:

```sh
git clone https://github.com/rrenannn/apirest-go.git
cd apirest-go
```

Set a local database password in your shell, then start the API and PostgreSQL:

**Bash / Zsh**

```sh
export DB_PASSWORD='choose-a-local-password'
docker compose up --build
```

**PowerShell**

```powershell
$env:DB_PASSWORD = 'choose-a-local-password'
docker compose up --build
```

The API listens on [http://localhost:8080](http://localhost:8080). PostgreSQL is exposed on port `5433` for local development. Do not commit real credentials.

## API endpoints

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/products` | List products |
| GET | `/product/{id}` | Get a product by ID |
| POST | `/product` | Create a product |
| PUT | `/product/{id}` | Update a product |
| DELETE | `/product/{id}` | Delete a product |

Example request body for `POST /product`:

```json
{
  "nome": "Refrigerator",
  "descricao": "Frost-free refrigerator",
  "preco": 3499.99,
  "data_venda": "2025-02-22"
}
```

## API documentation

With the application running, open [Swagger UI](http://localhost:8080/swagger/index.html).

## SQLC

Database queries are defined in `db/queries.sql`. Regenerate the Go database code after changing those queries:

```sh
sqlc generate
```
