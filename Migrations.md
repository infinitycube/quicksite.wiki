## Using Doctrine Migrations

Doctrine Migrations offer additional functionality on top of the database abstraction layer (DBAL) for versioning your database schema and easily deploying changes to it.

When ever you make a change in an existing Entity or you created a new Entity, you need to update the database schema before you use the Entity in your application.

Doctrine Migrations is pre-bundled with QuickSite. You may use the command-line tools to generate and execute migrations.

**For Docker Users**

You need to login to bash terminal of the web server container to generate and execute migrations.

```bash
$ docker exec -it quick_site bash
```

### Generate a Migration

The following command will generate a new migration file in `./src/Migrations/` directory if there is any difference in schema on Database Server and Entities in `./src/Entity` directory.

```bash
php vendor/bin/doctrine-migrations migrations:diff
```

The generated migration file have `up` and `down` functions which is used to **update** or **rollback** the change in database schema.

### Execute Migrations

The command for executing a migration is ...

```bash
php vendor/bin/doctrine-migrations migrations:execute [--up | -- down] [migration-version]
```

Migrate upto the latest available migration with the command below.

```bash
php vendor/bin/doctrine-migrations migrations:migrate
```

To rollback migrations by deleting all tracked versions and insert the one version that exists in the Migrations directory, the following command is used.

```bash
php vendor/bin/doctrine-migrations migrations:rollup
```

### Other Migration Related Commands

To see if the migrations are up to date, you may use the following command.

```bash
php vendor/bin/doctrine-migrations migrations:up-to-date
```

To get the latest migration version...

```bash
php vendor/bin/doctrine-migrations migrations:latest
```

To get whole status on migrations you may use the command below.

```bash
php vendor/bin/doctrine-migrations migrations:status
```

To know more about Doctrine Migrations, please visit [Doctrine Migrations Home Page](https://www.doctrine-project.org/projects/migrations.html)
