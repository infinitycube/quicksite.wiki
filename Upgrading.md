## Upgrading to 2.0

QuickSite 2.0 moves to PHP 8.4 and the current major versions of its packages. New projects get everything below automatically. For a project created with 1.x, use this list to update your own code.

### Requirements

- **PHP 8.4.1 or newer** (1.x ran on PHP 7.2 and later).
- **MySQL 8** or a compatible MariaDB.
- **Docker Compose v2**: use `docker compose` instead of `docker-compose`.

### Package versions

| Package | 1.x | 2.0 |
| --- | --- | --- |
| Doctrine ORM | 2.7 | 3.8 |
| Doctrine DBAL | 2 | 4.6 |
| Doctrine Migrations | 2 | 3.9 |
| PHP-DI | 6 | 7.1 |
| Slim | 4.4 | 4.15 |
| Monolog | 2 | 3 |
| PHPUnit _(dev)_ | 7.5 | 13 |

New in 2.0:

- `vlucas/phpdotenv` 5, for `.env` support
- `symfony/console` 8.1, for the `quicksite` console
- `illuminate/collections` 13, used by the helpers
- `symfony/cache` 8.1, which Doctrine ORM 3 uses for its metadata and query caches

### Configuration and `.env`

- In 1.x, settings were hard-coded in `./app/settings.php`. In 2.0, they're read from environment variables, with the old values kept as defaults.
- **`.env.example`** is the template, and `composer create-project` copies it to `.env`. Move your 1.x database and other settings into `.env`.
- `.env` is optional and git-ignored: every setting has a default, and real environment variables take priority.
- `DB_HOST` defaults to `db`, the Docker service name.

See [Configuration](./Configuration) for all settings.

### Entities: annotations to attributes

Doctrine ORM 3 reads PHP attributes, not DocBlock annotations. Convert each entity:

```php
// 1.x
/**
 * @ORM\Entity
 * @ORM\Table(name="todo")
 */
class Todo
{
    /** @ORM\Column(type="boolean", name="is_complete") */
    protected $isComplete = false;
}

// 2.0
#[ORM\Entity]
#[ORM\Table(name: 'todo')]
class Todo
{
    #[ORM\Column(name: 'is_complete', type: 'boolean')]
    protected bool $isComplete = false;
}
```

### Doctrine code changes

- Use class names instead of short aliases: `getRepository(Country::class)`, not `getRepository(':Country')`.
- `flush()` takes no arguments: `$em->flush($entity)` becomes `$em->flush()`.
- Type-hint `Doctrine\ORM\EntityManagerInterface` in constructors. `EntityManager` still works too.
- With DBAL 4, `$connection->getWrappedConnection()` is now `getNativeConnection()`, and `fetchAll()` is now `fetchAllAssociative()`.
- In migrations, check the platform with `$this->connection->getDatabasePlatform() instanceof AbstractMySQLPlatform` instead of comparing `getName()`.

### Migrations configuration

- `migrations.json` uses the Migrations 3 format, with a `table_storage` block and `migrations_paths`.
- `cli-config.php` now returns a `DependencyFactory`.
- Executed versions are still tracked in the `app_migration_versions` table, now with a 191-character version column, because Migrations 3 stores full class names.

If your 1.x database already has migrations, run `php vendor/bin/doctrine-migrations migrations:sync-metadata-storage` once after upgrading so Migrations 3 can update its tracking table.

### Logging

Monolog 3 uses the `Level` enum: `Logger::DEBUG` becomes `Monolog\Level::Debug`.

### Console commands

2.0 adds the `quicksite` console (`php quicksite list`), with `make:migration` and `make:migrationdiff` shortcuts. It's built on Symfony Console 8, so register your own commands in `app/console.php` with `addCommand()`, and have them return `Command::SUCCESS` or `Command::FAILURE` from `execute()`.

### Docker

- The `site` service builds from `docker/php/Dockerfile` (PHP 8.4 CLI with `pdo_mysql`, `zip` and Composer).
- The database is MySQL 8.4.
- Containers no longer have fixed names. Open a shell with `docker compose exec site bash` instead of `docker exec -it quick_site bash`.

### Front end

The example views use Bootstrap 5.3 and Bootstrap Icons, without jQuery or Popper. The Todo example uses Vue 3. If you built pages on the 1.x layout, update Bootstrap 4 markup, for example `data-toggle` to `data-bs-toggle` and `ml-auto` to `ms-auto`.

### Tests

2.0 moves to PHPUnit 13 and adds example unit and feature tests. Run them with `composer test`. See [Testing](./Testing).
