You can run app in Docker containers. It is easier and faster if you will set up everything manually.

> WARNING! Our Docker configuration only for using on local machine only for tests. For using Docker in production you should create your own configuration.

> TIP! Generate `.env` files via `yarn gen:dotenv` before start.

## Requirements

- [docker](https://docs.docker.com/install/)
- [docker-compose](https://docs.docker.com/compose/install/)

> WARNING! All commands must be executed in [docker](https://github.com/AlendoStudio/api.auction.chvcm.ru/tree/master/docker) directory.

## DB only

For contributors maybe will be useful to run only databases for tests:

```bash
docker-compose -f dc-db-dev.yml up -d
```

## Production

> WARNING! This step also include [previous step](#db-only)

For frontend developers maybe will be useful to run backend for tests:

```bash
docker-compose -f dc-db-dev.yml -f dc-dev.yml up -d
```

Default behaviour:

- `CORS` allowed for any host
- `reCAPTCHA` disabled
- Mail Server work as mailtrap

> WARNING! You can change environment variables to override default behaviour.

Now you can explore services:

| Service     | Connection URL          |
| ----------- | ----------------------- |
| Backend     | <http://localhost:8080> |
| Mail Server | <http://localhost:8081> |

### Configure Mail Server

Visit [Mail Server](http://localhost:8081) and apply following settings:

| Name                | Value                    |
| ------------------- | ------------------------ |
| Mailserver hostname | `ilovebender.com`        |
| Administrator email | `bender@ilovebender.com` |
| Password            | `killallhumans`          |

Hooray! Now you can create any [virtual domains](http://localhost:8081/admin/domain/) (e.g. `yandex.ru` or `outlook.com`).

#### Test mail server

```bash
docker-compose -f dc-db-dev.yml -f dc-dev.yml exec web yarn workspace @alendo/api.auction.chvcm.ru run test-email --to bender@ilovebender.com
```

Bender should get message with `Lorem Ipsum`.

### Create AWS S3 bucket

```bash
docker-compose -f dc-db-dev.yml -f dc-dev.yml exec web yarn workspace @alendo/api.auction.chvcm.ru run mkbucket
```

### Create database from `schema-up.sql`

```bash
docker-compose -f dc-db-dev.yml -f dc-dev.yml exec web yarn workspace @alendo/api.auction.chvcm.ru run schemaup
```

### Register first administrator

```bash
docker-compose -f dc-db-dev.yml -f dc-dev.yml exec web yarn workspace @alendo/api.auction.chvcm.ru run mkadmin --email bender@ilovebender.com --name bender --phone +79123456789 --language ru
```

## Cleanup

Remove all containers:

```bash
docker rm $(docker ps -qa)
```

Remove all images:

```bash
docker rmi $(docker images -q)
```
