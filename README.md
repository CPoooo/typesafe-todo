# Typesafe Todo API

A small REST API for todo lists, with accounts. Every user sees only their own todos, and a request with a bad body gets turned away before it reaches the database.

It's written in TypeScript with Express, Drizzle, Zod and Postgres. Yes, it's a lot of care for a todo list. That was the point.

![Five requests and the real answers: a todo created, one finished, a blank title refused, a bad id refused, and a request without a token refused](docs/images/requests.png)

## What's worth a look

- **One schema, types everywhere.** The tables are defined once in [`src/db/schema.ts`](src/db/schema.ts), and Drizzle works out the types for every query from there.
- **Every request body goes through Zod** before anything else happens. A title made of spaces is a 400, not a row in the database. ([`src/handlers/todoHandlers.ts`](src/handlers/todoHandlers.ts))
- **Your todos are yours.** Every query filters by the user in the token, so asking for someone else's todo gives a 404 and doesn't even confirm that it exists.
- **48 tests** cover the good paths and the bad ones: wrong passwords, missing tokens, bad ids, a database that falls over. They replace the database with a stand-in, so they need no setup and finish in about a second.

## The routes

| Method | Route | What it does |
| --- | --- | --- |
| POST | `/auth/register` | Makes an account and returns a token |
| POST | `/auth/login` | Returns a token |
| POST | `/auth/signout` | Says goodbye. The client throws the token away |
| GET | `/todos` | Lists your todos, newest first |
| GET | `/todos/:id` | Gets one |
| POST | `/todos` | Adds one: `{"title": "Buy milk"}` |
| PATCH | `/todos/:id` | Changes the `title`, `completed`, or both |
| DELETE | `/todos/:id` | Deletes one |

Every `/todos` route needs an `Authorization: Bearer <token>` header. `GET /todos` also takes `?completed=true` or `false`, and `?sort=createdAt` for oldest first.

## Try the tests

You need Node 20 or newer. No database, no settings:

```bash
git clone https://github.com/CPoooo/typesafe-todo.git
cd typesafe-todo
npm install
npm test
```

## Run the server

You need a free [Neon](https://neon.com) database. The code talks to Neon over HTTP, so a plain local Postgres won't work without changing [`src/db/db.ts`](src/db/db.ts).

```bash
cp .env.example .env     # then fill in DATABASE_URL and SECRET_KEY
npx drizzle-kit push     # creates the tables
npm run dev              # http://localhost:3000
```

`openssl rand -hex 64` makes a good `SECRET_KEY`.

Then say hello:

```bash
curl -X POST http://localhost:3000/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "sam@example.com", "name": "Sam", "password": "correct-horse"}'
```

## What I'd do next

- Make tokens expire. Right now one works until the secret changes.
- Set a minimum password length.
- Run the tests on GitHub for every change.

## License

MIT
