# Docker

You can run app in Docker containers. It is easier and faster if you will set up everything manually.

> WARNING! Our Docker configuration only for using on local machine only for tests. For using Docker in production you should create your own configuration.

## Requirements

- [docker](https://docs.docker.com/install/)
- [docker-compose](https://docs.docker.com/compose/install/)

## DB only

For contributors maybe will be useful to run databases for tests:

```bash
docker-compose -f docker-compose.db.yml up --build
```
Now you can connect to databases:

| DB         | Connection credentials                                 |
| ---------- | ------------------------------------------------------ |
| PostgreSQL | postgresql://postgres:postgres@localhost:5432/postgres |
| Redis      | redis://localhost:6379                                 |

## Production

> WARNING! This step also include [previous step](#db)

Default behaviour:

- `CORS` allowed for any host
- `reCAPTCHA` disabled
- World wide email messaging

> WARNING! You can change environment variables to override default behaviour

For frontend developers maybe will be useful to run backend for tests:

```bash
docker-compose -f docker-compose.db.yml -f docker-compose.production.yml up --build
```

Now you can explore services:

| Service     | Connection URL         |
| ----------- | ---------------------- |
| Backend     | http://localhost:8080  |
| Mail Server | http://localhost:8081  |

### Configure mail server

Visit [Mail Server](http://localhost:8081) and apply following settings:

| Name                | Value                    |
| ------------------- | ------------------------ |
| Mailserver hostname | `ilovebender.com`        |
| Administrator email | `bender@ilovebender.com` |
| Password            | `killallhumans`          |

Hooray! Now you can create any [virtual domains](http://localhost:8081/admin/domain/) (e.g. `yandex.ru` or `outlook.com`) and unlimited [email accounts](http://localhost:8081/admin/box/) for registration.

Do not worry, no message will be transmitted to the outside world. Built-in DNS server will resolve any domain as `localhost`.

#### Test mail server

```bash
docker-compose -f docker-compose.db.yml -f docker-compose.production.yml exec web yarn test-email --to "bender@ilovebender.com"
```

Bender should get message with Lorem Ipsum.

### Apply all database migrations

```bash
docker-compose -f docker-compose.db.yml -f docker-compose.production.yml exec web yarn migrate
```

### Register first administrator

```bash
docker-compose -f docker-compose.db.yml -f docker-compose.production.yml exec web yarn mkadmin --email "bender@ilovebender.com" --name bender --phone +79123456789 --language "en"
```

## Cleanup

Remove containers:

```bash
docker rm $(docker ps -qa)
```

Remove images:

```bash
docker rmi $(docker images -q)
```
