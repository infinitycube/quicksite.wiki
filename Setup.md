## Setup Project

You can set up your Slim 4 project with QuickSite with one command in a terminal or command prompt.

```bash
$ composer create-project infinitycube/quicksite myproject
```

Composer also copies `.env.example` to `.env` for you. See [Configuration](./Configuration) for what you can set there.

Go to your project directory

```bash
$ cd myproject
```

### With Docker

If you have Docker installed and running, you can start your development server right away.

```bash
$ docker compose up
```

The first run builds a PHP 8.4 image with the `pdo_mysql` and `zip` extensions and Composer, which takes a few minutes. `docker compose up` starts three services:

1. **site**: the web server at `http://localhost:8080/`
2. **phpmyadmin**: phpMyAdmin at `http://localhost:9191/` (user name: `user`, password: `secret`)
3. **db**: a MySQL 8.4 server, also reachable from your machine on port `3306`

To open a shell in the web server container while it's running:

```bash
$ docker compose exec site bash
```

> QuickSite 2.0 uses Docker Compose v2, so the command is `docker compose` (with a space). The old `docker-compose` and `docker exec -it quick_site bash` commands from 1.x no longer apply.

### Without Docker

Without Docker, create a database and a user with access to it on your local MySQL server. Then set the connection details in your `.env` file:

```ini
DB_HOST=127.0.0.1
DB_NAME=quick_site
DB_PORT=3306
DB_USER=user
DB_PASSWORD=secret
```

Now you can start the local server

```bash
$ composer start
```

Point your browser to `http://localhost:8080/` to view the site.

### Example Todo App

To make the example Todo app work, you need to run the migration bundled with this scaffolding.

If you use Docker, open a shell in the web server container first; otherwise skip this step.

```bash
$ docker compose exec site bash
```

Now run the bundled migration.

```bash
$ php vendor/bin/doctrine-migrations migrations:migrate
```

You can now view the Todo app at `http://localhost:8080/todo/`. It's a Vue 3 app that calls the JSON API at `/api/todos`, which uses Doctrine ORM underneath.

### Run the tests

To check that everything works, run the bundled tests. They don't need a database.

```bash
$ composer test
```

See [Testing](./Testing) for more.
