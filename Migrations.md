## Using Doctrine Migrations

Doctrine Migrations adds functionality on top of the database abstraction layer (DBAL) for versioning your database schema and deploying changes to it.

Whenever you change an existing entity or create a new one, update the database schema before you use the entity in your application.

Doctrine Migrations 3 comes with QuickSite. Use its command-line tool to generate and run migrations. It's configured in `migrations.json` and `cli-config.php`:

- Migrations are saved in `./src/Migrations` with the namespace `App\Migrations`.
- Executed versions are tracked in the `app_migration_versions` table.

**For Docker users**

Open a shell in the web server container to generate and run migrations.

```bash
$ docker compose exec site bash
```

You can also run a single command without opening a shell, for example:

```bash
$ docker compose exec site php vendor/bin/doctrine-migrations migrations:status
```

### Generate a Migration

The following command compares the schema on the database server with the entities in `./src/Entity`. If there's any difference, it generates a new migration file in `./src/Migrations/`.

```bash
php vendor/bin/doctrine-migrations migrations:diff
```

To generate an empty migration that you fill in yourself:

```bash
php vendor/bin/doctrine-migrations migrations:generate
```

The QuickSite console has shortcuts for both: `php quicksite make:migrationdiff` and `php quicksite make:migration`.

Each generated migration file has an `up` method to **apply** the change to the database schema and a `down` method to **roll it back**.

### Run Migrations

Migrate up to the latest available migration with this command:

```bash
php vendor/bin/doctrine-migrations migrations:migrate
```

To run or roll back a single migration, pass its full class name:

```bash
php vendor/bin/doctrine-migrations migrations:execute --up 'App\Migrations\Version20200330225418'
php vendor/bin/doctrine-migrations migrations:execute --down 'App\Migrations\Version20200330225418'
```

To migrate to a particular version, use `prev` to go back one migration or `first` to go back before all migrations:

```bash
php vendor/bin/doctrine-migrations migrations:migrate prev
```

To delete all tracked versions and record only the single migration in the Migrations directory, use the following command.

```bash
php vendor/bin/doctrine-migrations migrations:rollup
```

### Other Migration Commands

To see if the migrations are up to date:

```bash
php vendor/bin/doctrine-migrations migrations:up-to-date
```

To get the latest migration version:

```bash
php vendor/bin/doctrine-migrations migrations:latest
```

To see the full status of your migrations:

```bash
php vendor/bin/doctrine-migrations migrations:status
```

To list every available migration and whether it has run:

```bash
php vendor/bin/doctrine-migrations migrations:list
```

To learn more about Doctrine Migrations, visit the [Doctrine Migrations home page](https://www.doctrine-project.org/projects/migrations.html).
