# API_Rest

REST API built with Node.js, Express, TypeScript, Yup, Knex, and SQLite. The project is structured as a learning-oriented backend API with request validation, database migration support, and automated endpoint tests.

## Tech Stack

- Node.js 18
- TypeScript
- Express
- Yup for request validation
- Knex for database migrations and query configuration
- SQLite for local development
- Jest and Supertest for tests
- ESLint for code quality

## Requirements

- Node.js 18.x
- npm or Yarn

## Getting Started

Install dependencies:

```bash
npm install
```

Create a local environment file from the example:

```bash
cp .env.example .env
```

Configure the environment variables:

```env
PORT=4444
NODE_ENV=development
```

Run database migrations:

```bash
npm run knex:migrate
```

Start the development server:

```bash
npm start
```

By default, the API listens on `http://localhost:4444` when `PORT` is not defined.

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the API in development mode with `ts-node-dev`. |
| `npm test` | Runs the Jest test suite. |
| `npm run postinstall` | Compiles TypeScript into the `build` directory. |
| `npm run production` | Runs the compiled application from `build/index.js`. |
| `npm run knex:migrate` | Runs the latest Knex migrations. |
| `npm run knex:rollback` | Rolls back the latest migration batch. |
| `npm run knex:rollback-all` | Rolls back all migrations. |
| `npm run knex:seed` | Runs Knex seeds. |

## API Reference

Base URL:

```text
http://localhost:4444
```

### Health Route

```http
GET /
```

Returns a simple text response from the API.

### Cities

```http
GET /cities
```

Returns a paginated list of cities.

Supported query parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `page` | number | Optional page number. Must be greater than `0`. |
| `limit` | number | Optional result limit. Must be greater than `0`. |
| `number` | string | Optional string filter currently accepted by validation. |

Response headers include `x-total-count`.

```http
POST /cities
```

Creates a city.

Request body:

```json
{
  "name": "Sao Paulo"
}
```

Validation rules:

- `name` is required
- `name` must have at least 3 characters

```http
GET /cities/:id
```

Returns a city by ID.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | number | Required positive integer. |

```http
PUT /cities/:id
```

Updates a city by ID.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | number | Required positive integer. |

Request body:

```json
{
  "name": "Rio de Janeiro"
}
```

```http
DELETE /cities/:id
```

Deletes a city by ID.

Path parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `id` | number | Required positive integer. |

## Validation

Request validation is handled by the shared validation middleware in `src/server/shared/middleware/Validation.ts`. Schemas are defined with Yup in each controller, keeping validation close to the route behavior.

Validation errors follow this shape:

```json
{
  "errors": {
    "body": {
      "name": "name is a required field"
    }
  }
}
```

## Database

Knex is configured in `src/server/database/knex/Environment.ts`.

Development uses SQLite with the database file located at:

```text
database.sqlite
```

Tests use an in-memory SQLite database.

Migrations are stored in:

```text
src/server/database/migrations
```

## Project Structure

```text
src/
  index.ts                         Application entry point
  server/
    Server.ts                      Express server setup
    routes/                        API route definitions
    controllers/                   Route handlers and validation schemas
    database/                      Knex config, migrations, and table names
    shared/                        Shared middleware and services
tests/
  cities/                          City endpoint tests
  jest.setup.ts                    Test setup
```

## Testing

Run all tests:

```bash
npm test
```

The test suite uses Jest and Supertest to validate the city endpoints and request validation behavior.

## Current Status

The API routes and validation layer are in place. City handlers currently return fixed/mock responses, so persistence behavior is prepared through Knex but not fully connected to the controllers yet.

## License

This project is licensed under the MIT License.
