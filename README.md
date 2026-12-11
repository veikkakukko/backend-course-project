# Wohii Quiz: REST API and web client

A full-stack quiz game where users sign up, write their own quiz questions (with optional images
and keywords), answer other players' questions and compete on a top-five leaderboard. The focus
of the project is the backend: a REST API built with Express 5, Prisma and MySQL, with JWT
authentication, input validation, centralized error handling, structured logging, automated
tests and a Docker setup.

![Node.js](https://img.shields.io/badge/Node.js-22-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Vitest](https://img.shields.io/badge/Tested%20with-Vitest-6E9F18?logo=vitest&logoColor=white)

## Features

- **Authentication:** registration and login with bcrypt-hashed passwords and JWTs (1-hour expiry).
  Registration is protected by a Cloudflare Turnstile CAPTCHA.
- **Questions (CRUD):** create, list, view, edit and delete quiz questions. Only the author can
  edit or delete a question (ownership middleware).
- **Image uploads:** optional image per question via Multer, limited to image files of up to 5 MB.
- **Keywords:** tag questions with comma-separated keywords and filter the list by keyword.
- **Pagination:** `page` and `limit` query parameters, with limits clamped to 1–100.
- **Gameplay:** answer a question and the attempt is stored per user; each question shows whether
  you've already solved it.
- **Leaderboard:** top five players by number of correct answers.
- **Random questions:** fetch ten random questions for a quick round.

## Engineering highlights

- **Layered Express app:** routes, middleware and shared libraries are separated, and `app.js` is
  kept apart from the server entry point so tests can import the app without starting a server.
- **Centralized error handling:** custom error classes (`ValidationError`, `UnauthorizedError`,
  `ForbiddenError`, `NotFoundError`, `ConflictError`) are mapped to HTTP status codes in a single
  error-handling middleware, together with Zod, Multer, JWT and JSON parse errors.
- **Validation:** request bodies are validated with Zod schemas.
- **Database:** relational schema with Prisma (users, questions, attempts, keywords with a
  many-to-many relation) and versioned migrations.
- **Logging:** structured request logging with Pino.
- **Testing:** integration tests with Vitest and Supertest against a real test database, covering
  authentication, authorization (users can't modify others' questions), validation errors, 404s,
  gameplay and pagination edge cases. Coverage reports via V8.
- **Containerized:** Dockerfile and Docker Compose setup for the app and MySQL, with a database
  health check and migrations applied automatically on startup.

## Tech stack

| Area | Tools |
| --- | --- |
| Runtime and framework | Node.js 22, Express 5 |
| Database | MySQL 8, Prisma ORM |
| Auth and security | JSON Web Tokens, bcrypt, Cloudflare Turnstile |
| Validation and uploads | Zod, Multer |
| Logging | Pino, pino-http |
| Testing | Vitest, Supertest, V8 coverage, Bruno API collection |
| DevOps | Docker, Docker Compose |
| Frontend | Vanilla HTML, CSS and JavaScript (served by Express) |

## API overview

All `/api/questions` routes require an `Authorization: Bearer <token>` header.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Create an account and get a token |
| `POST` | `/api/auth/login` | Log in and get a token |
| `GET` | `/api/questions?page=&limit=&keyword=` | List questions (paginated, optional keyword filter) |
| `GET` | `/api/questions/random` | Get ten random questions |
| `GET` | `/api/questions/:id` | Get one question |
| `POST` | `/api/questions` | Create a question (multipart: `q`, `a`, `keywords`, `image`) |
| `PUT` | `/api/questions/:id` | Edit your own question |
| `DELETE` | `/api/questions/:id` | Delete your own question |
| `POST` | `/api/questions/:id/play` | Submit an answer and get the result |
| `GET` | `/api/topfive` | Leaderboard: top five players |

A ready-made [Bruno](https://www.usebruno.com/) collection for trying the API is in
[`quiz-game/`](quiz-game).

## Project structure

```
prisma/
  schema.prisma        data model
  migrations/          versioned database migrations
  seed.js              sample data
src/
  app.js               Express app: middleware, routes, error handling
  index.js             server entry point and graceful shutdown
  routes/              auth, questions, topfive
  middleware/          JWT auth, ownership check, error handler
  lib/                 Prisma client, logger, error classes
  public/              web client (HTML, JS) and uploaded images
tests/                 Vitest + Supertest integration tests
quiz-game/             Bruno API collection
Dockerfile
docker-compose.yml
```

## Getting started

### With Docker

```bash
cp .env.example .env     # then set JWT_SECRET and TURNSTILE_SECRET
docker compose up --build
```

The app runs at http://localhost:3000, and MySQL is exposed on port 3300.

### Locally

Requires Node.js 22 and a running MySQL database.

```bash
npm install
cp .env.example .env     # point DATABASE_URL to your database
npm run db:migrate
npm run db:seed          # optional sample data
npm run dev
```

### Tests

The tests run against a separate database configured in `.env.test`.

```bash
npm run test:setup       # apply migrations to the test database
npm test
npm run test:coverage
```

## Background

This is coursework for a backend development course at the University of Eastern Finland, built
by following the course's instructions and assignments. The app was deployed for a short time to
demonstrate it to the teacher and is no longer running, so there is no live demo. The code is
kept here as a reference for the backend work.

## License

[MIT](LICENSE)
