# Meme Museum — Server

REST API of **Meme Museum**, a community for sharing memes, written in Node.js with Express 5. It manages users, memes with images, tags, comments and votes, and serves the project's single-page application.

![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express%205-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma%20ORM-2D3748?logo=prisma&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?logo=jsonwebtokens&logoColor=white)

> University project for the Web Technologies course at the University of Naples Federico II.
> Client: [mememuseum-client](https://github.com/Danilo-Scala/mememuseum-client)

---

## Overview

Anyone can browse the board; posting and interacting need an account. The server has two levels of access:

| User | What they can do |
|---|---|
| **Visitor** | Browses the memes, filters them by tag, sorts them by date or by votes, sees the meme of the day, reads comments and votes |
| **Registered user** | Uploads memes with an image, title, description and tags, comments, votes up or down, changes username, password and profile picture, deletes their own memes or the whole account |

## Architecture

```mermaid
flowchart LR
    Client["Client<br/>React 19 · Vite"] -->|REST / JSON with JWT<br/>images on /uploads| API["Server<br/>Node.js · Express 5"]
    API -->|Prisma ORM| DB[("PostgreSQL")]
    API -->|Multer| FS[("uploads/ folder<br/>images")]
```

Every request follows the same path: **route** (one router per resource, mounted under `/api`) → **middleware** (JWT check, upload with Multer) → **controller** (validation, logic and Prisma queries) → **PostgreSQL**.

## Main technical choices

- **Stateless authentication with JWT.** Login and sign-up return a signed token that holds the user's id and username and expires after 24 hours. A middleware checks it and passes the user to the controllers: reads are public, writes need the token.
- **Passwords with bcrypt.** Passwords are stored as salted hashes. The server also checks their strength (at least 8 characters, one capital letter, one digit and one special character), both at sign-up and when the profile is changed.
- **Image upload with Multer.** Each file is saved on disk with a unique name, and accepted only if it is a JPEG, PNG, GIF or WEBP under 5 MB. Express then serves the images as static files on `/uploads`.
- **Prisma ORM with versioned migrations.** The database schema is defined in `schema.prisma` and its changes are tracked with Prisma Migrate. The Prisma client uses the PostgreSQL driver adapter over a `pg` connection pool.
- **One vote per user, enforced by the database.** A uniqueness constraint on user and meme prevents double votes. The same call adds the vote, changes it if the value is the opposite, or removes it if it is the same as the vote already cast.
- **Pagination and filters.** Meme lists are paginated (10 per page) and return the metadata for navigation (`currentPage`, `totalPages`, `totalItems`). The tag filter ignores case, and new tags are stored in lower case to avoid duplicates.
- **Stateless meme of the day.** The meme is chosen from the day of the year: every user sees the same meme for the whole day, and nothing is stored in the database.
- **Ownership check.** Users can delete only their own memes; otherwise the server answers `403`.

## Data model

```mermaid
erDiagram
    USER ||--o{ MEME : posts
    USER ||--o{ COMMENT : writes
    USER ||--o{ VOTE : casts
    MEME ||--o{ COMMENT : receives
    MEME ||--o{ VOTE : receives
    MEME }o--o{ TAG : tagged
```

## Main API

Every endpoint is under the `/api` prefix.

| Area | Public | With authentication |
|---|---|---|
| Authentication | `POST /auth/register` · `POST /auth/login` | |
| Memes | `GET /memes` (paginated with `?page=`, filter `?tag=`) · `GET /memes/search` (as above, plus `?sortBy=` `date_desc`, `date_asc`, `most_upvoted`, `most_downvoted`) · `GET /memes/daily` · `GET /memes/{id}` | `POST /memes` (multipart, with an image) · `DELETE /memes/{id}` |
| Tags | `GET /tags` (`?search=` for autocompletion) | `POST /tags` |
| Comments | `GET /comments/{memeId}` | `POST /comments/{memeId}` |
| Votes | `GET /votes/{memeId}` | `POST /votes/{memeId}` (`value`: `1` or `-1`) |
| Profile | | `GET /users/profile` · `PUT /users/update-profile` (multipart, optional image) · `DELETE /users/delete-account` |

Endpoints with authentication need the header `Authorization: Bearer <token>`. Uploaded images are available at `GET /uploads/{filename}`.

## Running it locally

**Requirements:** Node.js 20.19 or later, Docker (for PostgreSQL).

1. Clone the repository and install the dependencies:

   ```bash
   git clone https://github.com/Danilo-Scala/mememuseum-server.git
   cd mememuseum-server
   npm install
   ```

2. Start the database:

   ```bash
   docker run -d --name mememuseum-postgres -e POSTGRES_PASSWORD=postgres -p 5432:5432 postgres:16
   ```

3. Create the `.env` file from the example (no credentials are stored in the repository):

   ```bash
   cp .env.example .env
   ```

   | Variable | Description |
   |---|---|
   | `DATABASE_URL` | PostgreSQL connection string, for example `postgresql://postgres:postgres@localhost:5432/postgres` |
   | `JWT_SECRET` | Key used to sign the tokens. To generate one: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
   | `PORT` | Server port (optional, `5000` by default) |

4. Create the tables and generate the Prisma client:

   ```bash
   npx prisma migrate deploy
   npx prisma generate
   ```

5. Start the server:

   ```bash
   npm run dev
   ```

The server starts on `http://localhost:5000`. For a quick check, `GET /api/test` answers with a confirmation message. The `uploads/` folder for the images is created automatically on the first run.

On macOS port 5000 may already be taken by the AirPlay receiver: in that case set another port in the `.env` file, for example `PORT=3000`.

## Project structure

```
mememuseum-server/
├── index.js               starts Express, CORS, static files and the /api routers
├── prisma.config.ts       Prisma configuration (schema, migrations, DATABASE_URL)
├── prisma/
│   ├── schema.prisma      data model
│   └── migrations/        SQL migrations
└── src/
    ├── config/prisma.js   Prisma client with the PostgreSQL adapter
    ├── routes/            one router per resource, gathered in routes/index.js
    ├── middleware/        JWT check and upload with Multer
    └── controllers/       endpoint logic and Prisma queries
```

## Known limits and next steps

- **Automated tests.** The server has no tests yet; the client has an end-to-end suite with Cypress. The next step is to add integration tests of the API, for example with Jest and Supertest.
- **Sorting by votes.** For the `most_upvoted` and `most_downvoted` orders the server loads every meme with its votes, sorts them in JavaScript and then paginates. This works with little data; with more, the sorting should happen in the database, with an aggregate query or a vote counter on the meme.
- **Cascading deletes.** When a meme or an account is deleted, the related votes and comments are removed by the controllers with separate queries, outside a transaction. Defining `onDelete: Cascade` in the schema or using `prisma.$transaction` would be more robust.
- **Images.** They are saved on the server's disk, and when a meme is deleted or a profile picture changes, the old file stays in the `uploads/` folder. In production they should move to dedicated storage.
- **Security.** CORS accepts requests from any origin and there is no limit on login attempts. The next step is to restrict CORS to the client's address and add rate limiting on the authentication routes.
- **Error handling.** Each controller handles its own errors, but upload errors (file too large or unsupported format) have no dedicated handler and reach the client as a generic error. A central error middleware would make the responses consistent.
- **Containers.** A `docker-compose.yml` would start the server and the database with a single command.

## Team

Developed by **Danilo Scala** ([@Danilo-Scala](https://github.com/Danilo-Scala)).
