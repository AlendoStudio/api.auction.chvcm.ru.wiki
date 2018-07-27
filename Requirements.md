## Common

- `Node.js` v8 LTS or v10
- GNU/Linux distribution :penguin: (but theoretically any OS that supports `Node.js`)

## Build

- `yarn` and `git`
- `PostgreSQL` headers (`libpq-dev` in Ubuntu/Debian)
- Build tools (`build-essential` in Ubuntu/Debian)

## Run for tests

- `PostgreSQL` v10
- `Redis` v4

> See [[testing]] for more information.

## Run in production

- All [this](#run-for-tests) requirements
- `SMTP` server
- `Google reCAPTCHA` v2 secret (optional)
