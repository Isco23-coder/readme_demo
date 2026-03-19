# Article API

A backend REST API built with Litestar, SQLAlchemy, and PostgreSQL.

---

## Tech Stack

- [Litestar](https://docs.litestar.dev) — ASGI web framework
- [SQLAlchemy](https://docs.sqlalchemy.org) — async ORM
- [Advanced Alchemy](https://docs.advanced-alchemy.litestar.dev) — repository pattern
- [Alembic](https://alembic.sqlalchemy.org) — database migrations
- [PostgreSQL](https://www.postgresql.org) — database
- [Docker](https://docs.docker.com) — containerization
- [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) — settings management
- [pwdlib](https://frankie567.github.io/pwdlib/) — password hashing
- [aiofiles](https://github.com/Tinche/aiofiles) — async file operations

---

## Setup

### 1. Clone the project

```bash
git clone <your-repo>
cd <your-repo>
```

### 2. Create `.env` from example

```bash
cp .env.example .env
```

Edit `.env` with your values:

```
DATABASE_URL=postgresql+asyncpg://postgres:password@db:5432/appdb
JWT_SECRET=change-this-to-a-secure-secret
JWT_ALG=HS256
JWT_EXPIRES_MIN=60
UPLOAD_DIR=app/uploads
MAX_UPLOAD_MB=10
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASS=your-smtp-password
SMTP_FROM=your@email.com
SMTP_USE_SSL=0
SMTP_USE_STARTTLS=1
PASSWORD_RESET_BASE_URL=http://localhost:8000/reset-password
```

### 3. Start the project

```bash
docker compose up --build -d
```

### 4. Run migrations

```bash
docker compose exec api alembic upgrade head
```

### 5. Access the API

- API: http://localhost:8000
- Swagger docs: http://localhost:8000/schema/swagger

---

## Environment Variables

| Variable                  | Description                  | Default                                                |
| ------------------------- | ---------------------------- | ------------------------------------------------------ |
| `DATABASE_URL`            | PostgreSQL connection string | `postgresql+asyncpg://postgres:password@db:5432/appdb` |
| `JWT_SECRET`              | Secret key for JWT signing   | `change-this-to-a-secure-secret`                       |
| `JWT_ALG`                 | JWT algorithm                | `HS256`                                                |
| `JWT_EXPIRES_MIN`         | JWT expiry in minutes        | `60`                                                   |
| `UPLOAD_DIR`              | Directory for uploaded files | `app/uploads`                                          |
| `MAX_UPLOAD_MB`           | Max upload size in MB        | `10`                                                   |
| `SMTP_HOST`               | SMTP server host             | `smtp.gmail.com`                                       |
| `SMTP_PORT`               | SMTP server port             | `587`                                                  |
| `SMTP_USER`               | SMTP login username          |                                                        |
| `SMTP_PASS`               | SMTP login password          |                                                        |
| `SMTP_FROM`               | From email address           |                                                        |
| `SMTP_USE_SSL`            | Use SSL for SMTP             | `0`                                                    |
| `SMTP_USE_STARTTLS`       | Use STARTTLS for SMTP        | `1`                                                    |
| `PASSWORD_RESET_BASE_URL` | Frontend reset password URL  | `http://localhost:8000/reset-password`                 |

---

## API Endpoints

### Auth

| Method | Path                            | Auth  | Description               |
| ------ | ------------------------------- | ----- | ------------------------- |
| POST   | `/api/v1/auth/register`         | No    | Register new user         |
| POST   | `/api/v1/auth/login`            | No    | Login, returns JWT        |
| POST   | `/api/v1/auth/password/forgot`  | No    | Send reset email          |
| POST   | `/api/v1/auth/password/reset`   | No    | Reset password with token |
| GET    | `/api/v1/users/me`              | Yes   | Get current user          |
| PATCH  | `/api/v1/admin/users/{user_id}` | Admin | Set role / disable user   |

### Articles

| Method | Path                      | Auth         | Description                        |
| ------ | ------------------------- | ------------ | ---------------------------------- |
| GET    | `/api/v1/articles`        | Optional     | List articles (anon = public only) |
| GET    | `/api/v1/articles/{id}`   | Optional     | Get article                        |
| POST   | `/api/v1/articles`        | Author/Admin | Create article (multipart)         |
| PATCH  | `/api/v1/articles/{id}`   | Author/Admin | Update article (multipart)         |
| DELETE | `/api/v1/articles/{id}`   | Author/Admin | Delete article                     |
| GET    | `/api/v1/articles/search` | Optional     | Search articles                    |

### Categories

| Method | Path                      | Auth  | Description     |
| ------ | ------------------------- | ----- | --------------- |
| GET    | `/api/v1/categories`      | No    | List categories |
| POST   | `/api/v1/categories`      | Admin | Create category |
| PATCH  | `/api/v1/categories/{id}` | Admin | Update category |
| DELETE | `/api/v1/categories/{id}` | Admin | Delete category |

---

## Roles & Permissions

| Role      | Permissions                                                        |
| --------- | ------------------------------------------------------------------ |
| Anonymous | Read public articles, search, list categories, register, login     |
| User      | Everything anonymous + read private articles + /users/me           |
| Author    | Everything user + create/edit/delete own articles                  |
| Admin     | Everything + manage any article + manage categories + manage users |

---

## Database Migrations

```bash
# generate new migration
docker compose exec api alembic revision --autogenerate -m "description"

# apply migrations
docker compose exec api alembic upgrade head

# rollback one migration
docker compose exec api alembic downgrade -1
```

---

## Quick Test (curl examples)

### Register

```bash
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "user@test.com", "password": "Test123!", "role": "USER"}'
```

### Login

```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@test.com", "password": "Test123!"}'
```

### Get articles (anonymous)

```bash
curl http://localhost:8000/api/v1/articles
```

### Get articles (authenticated)

```bash
curl http://localhost:8000/api/v1/articles \
  -H "Authorization: Bearer <your_token>"
```

### Create article with photo

```bash
curl -X POST http://localhost:8000/api/v1/articles \
  -H "Authorization: Bearer <your_token>" \
  -F "title=My Article" \
  -F "body=Article content" \
  -F "visibility=public" \
  -F "category_id=<category_uuid>" \
  -F "photo=@/path/to/image.jpg"
```

### Search articles

```bash
curl "http://localhost:8000/api/v1/articles/search?q=python&page=1&page_size=10"
```

### Forgot password

```bash
curl -X POST http://localhost:8000/api/v1/auth/password/forgot \
  -H "Content-Type: application/json" \
  -d '{"email": "user@test.com"}'
```

### Reset password

```bash
curl -X POST http://localhost:8000/api/v1/auth/password/reset \
  -H "Content-Type: application/json" \
  -d '{"token": "<token_from_email>", "new_password": "NewPass123!"}'
```

---

## Project Structure

```
app/
├── main.py                  # app entry point
├── database.py              # SQLAlchemy config
├── config.py                # settings (BaseSettings)
├── router.py                # route registration
├── upload_helper.py         # file upload utility
├── auth/
│   ├── security.py          # JWT config + optional user helper
│   └── guards.py            # role-based guards
├── db/
│   └── models/
│       ├── user.py
│       ├── article.py
│       ├── category.py
│       └── password_reset_token.py
└── modules/
    ├── accounts/            # auth + user endpoints
    ├── article/             # article endpoints
    └── category/            # category endpoints
```

---

## Reference Links

### Litestar

- [Official docs](https://docs.litestar.dev)
- [JWT Security backends](https://docs.litestar.dev/2/usage/security/jwt.html)
- [Guards & RBAC](https://docs.litestar.dev/2/usage/security/guards.html)
- [Multipart file upload](https://docs.litestar.dev/2/usage/requests.html)
- [Dependency Injection (Provide)](https://docs.litestar.dev/2/usage/dependency-injection.html)
- [Excluding endpoints from auth](https://docs.litestar.dev/2/usage/security/excluding-and-including-endpoints.html)
- [SQLAlchemy Plugin](https://docs.litestar.dev/2/usage/databases/sqlalchemy/index.html)

### Advanced Alchemy

- [Repository pattern](https://docs.advanced-alchemy.litestar.dev/latest/usage/repositories.html)
- [Filters (SearchFilter, CollectionFilter, LimitOffset)](https://docs.advanced-alchemy.litestar.dev/latest/reference/filters.html)
- [Litestar integration](https://docs.advanced-alchemy.litestar.dev/latest/usage/frameworks/litestar.html)

### Pydantic & pydantic-settings

- [Pydantic v2 docs](https://docs.pydantic.dev/latest/)
- [pydantic-settings — managing env vars with BaseSettings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- [Pydantic v2 model_config migration guide](https://docs.pydantic.dev/latest/concepts/config/)

### SQLAlchemy & Alembic

- [Async SQLAlchemy](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [Alembic migrations](https://alembic.sqlalchemy.org/en/latest/)
- [SQLAlchemy mapped columns](https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html)

### pwdlib — Password Hashing

- [Official docs](https://frankie567.github.io/pwdlib/)
- [GitHub repo](https://github.com/frankie567/pwdlib)
- [Why bcrypt for password hashing](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/)
- [Password hashing best practices](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

### aiofiles — Async File I/O

- [GitHub repo](https://github.com/Tinche/aiofiles)
- [PyPI page](https://pypi.org/project/aiofiles/)
  > "Ordinary local file IO is blocking and cannot easily be made asynchronous. This means doing file IO may interfere with asyncio applications, which shouldn't block the executing thread."
- [Working with files asynchronously in Python — Twilio Blog](https://www.twilio.com/en-us/blog/developers/tutorials/building-blocks/working-with-files-asynchronously-in-python-using-aiofiles-and-asyncio)
- [AIOFiles for AsyncIO in Python — Super Fast Python](https://superfastpython.com/aiofiles-for-asyncio-in-python/)
- [Asynchronous File I/O — Python From Zero To Hero](https://pythonz2h.com/chapter_03_object_oriented_and_advanced_python/series_12_asynchronous_programming_with_asyncio/asynchronous_file_io_aiofiles/)

### JWT

- [JWT introduction — jwt.io](https://jwt.io/introduction)
- [Understanding JWT — Auth0](https://auth0.com/docs/secure/tokens/json-web-tokens)

### Docker

- [Docker Compose docs](https://docs.docker.com/compose/)
- [Dockerfile best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

### ASGI vs WSGI

- [ASGI explained — Litestar](https://docs.litestar.dev/2/topics/asgi.html)
- [ASGI specification](https://asgi.readthedocs.io/en/latest/)
- [WSGI vs ASGI — Real Python](https://realpython.com/python-web-applications/#wsgi-vs-asgi)

---

## Learning Articles

### Password Hashing (pwdlib + bcrypt)

- [pwdlib guide — how to use PasswordHash with bcrypt](https://frankie567.github.io/pwdlib/guide/)
- [Hashing passwords in Python with bcrypt — GeeksforGeeks](https://www.geeksforgeeks.org/python/hashing-passwords-in-python-with-bcrypt/)
- [Password hashing using bcrypt in Python — DEV Community](https://dev.to/abbyesmith/password-hashing-using-bcrypt-in-python-2i08)
- [Python bcrypt tutorial with examples — ZetCode](https://zetcode.com/python/bcrypt/)
- [Why bcrypt — OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

### pydantic-settings (BaseSettings + .env)

- [Official pydantic-settings docs](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- [Settings and environment variables — FastAPI docs](https://fastapi.tiangolo.com/advanced/settings/)
  > FastAPI uses the same pattern we use — great practical example
- [Getting started with pydantic BaseSettings — Medium](https://medium.com/@giorgio.turtu/pydantic-base-settings-101-simplifying-config-management-in-python-7a16ee7a8a49)
- [Manage environment variables with pydantic — Towards Data Science](https://towardsdatascience.com/manage-environment-variables-with-pydantic/)
- [How to load configuration in pydantic — Medium](https://medium.com/@wihlarkop/how-to-load-configuration-in-pydantic-3693d0ee81a3)

### aiofiles (Async File I/O)

- [aiofiles GitHub — official repo](https://github.com/Tinche/aiofiles)
- [Working with files asynchronously in Python — Twilio Blog](https://www.twilio.com/en-us/blog/developers/tutorials/building-blocks/working-with-files-asynchronously-in-python-using-aiofiles-and-asyncio)
- [AIOFiles for AsyncIO in Python — Super Fast Python](https://superfastpython.com/aiofiles-for-asyncio-in-python/)
- [Asynchronous file I/O with aiofiles — Python From Zero To Hero](https://pythonz2h.com/chapter_03_object_oriented_and_advanced_python/series_12_asynchronous_programming_with_asyncio/asynchronous_file_io_aiofiles/)

### JWT Authentication

- [JWT introduction — jwt.io](https://jwt.io/introduction)
- [Understanding JWT — Auth0](https://auth0.com/docs/secure/tokens/json-web-tokens)
- [Litestar JWT security backends](https://docs.litestar.dev/2/usage/security/jwt.html)

### SQLAlchemy Async

- [Async SQLAlchemy docs](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html)
- [Using async SQLAlchemy with FastAPI — testdriven.io](https://testdriven.io/blog/fastapi-sqlalchemy/)
  > Same async patterns we use — good reference

### ASGI vs WSGI

- [ASGI specification](https://asgi.readthedocs.io/en/latest/)
- [WSGI vs ASGI — Real Python](https://realpython.com/python-web-applications/#wsgi-vs-asgi)
- [What is ASGI — Litestar docs](https://docs.litestar.dev/2/topics/asgi.html)

### Dependency Injection in Litestar

- [Litestar DI docs](https://docs.litestar.dev/2/usage/dependency-injection.html)
- [Dependency injection explained — DigitalOcean](https://www.digitalocean.com/community/tutorials/python-dependency-injection)

### Repository Pattern

- [Advanced Alchemy repository pattern](https://docs.advanced-alchemy.litestar.dev/latest/usage/repositories.html)
- [Repository pattern explained — Microsoft docs](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/infrastructure-persistence-layer-design)

### CRUD with SQLAlchemy & Repository Pattern

- [Advanced Alchemy CRUD example — official docs](https://docs.advanced-alchemy.litestar.dev/latest/usage/repositories.html)
- [Litestar + SQLAlchemy full example — official GitHub](https://github.com/litestar-org/advanced-alchemy/blob/main/examples/litestar/litestar_service.py)
- [Async CRUD with SQLAlchemy — testdriven.io](https://testdriven.io/blog/fastapi-sqlalchemy/)
  > Uses FastAPI but same async SQLAlchemy patterns apply
- [SQLAlchemy ORM tutorial — official docs](https://docs.sqlalchemy.org/en/20/orm/quickstart.html)
- [Building a REST API with async SQLAlchemy — Medium](https://medium.com/@estretyakov/the-ultimate-async-setup-fastapi-sqlmodel-alembic-pytest-ae5cdfc96064)
