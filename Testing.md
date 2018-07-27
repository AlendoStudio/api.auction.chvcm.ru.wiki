# In God we trust the rest we test

1. See [[requirements]] to tests (you can install databases from [[Docker]])
2. Use this environment variables for tests (<kbd>CTRL+C</kbd>/<kbd>CTRL+V</kbd> below text in your `.env` file):

```dotenv
# Node.js
NODE_ENV=staging
# @alendo/recaptcha
RECAPTCHA_SECRET=google
# DB
REDIS_URL=redis://localhost:6379
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/postgres
DATABASE_NATIVE=true
DATABASE_POOL_MAX_WEB=10
DATABASE_POOL_MAX_WORKER=10
# Web
PORT=8080
HOST=0.0.0.0
CORS_WHITELIST=http://localhost:3000
EXPRESS_BODY_PARSER_LIMIT=100kb
BUSBOY_LIMITS_FILESIZE=10mb
# Email
EMAIL_SMTP=smtps://username:password@smtp.example.com/?pool=true
EMAIL_FROM=Bender Bending Rodríguez <bender@ilovebender.com>
# Internal
JWT_SECRET=jwt
```

3. Lint test:

```bash
yarn lint
```

4. Run all tests:

```bash
yarn test
```

5. Run all tests with coverage:

```bash
yarn test-cov
```

6. Also you can run any test from IDE (e.g. [PhpStorm](https://www.jetbrains.com/help/phpstorm/running-unit-tests-on-mocha.html)) without any troubles.

7. Anyway Travis CI will test your code again :smiley:

