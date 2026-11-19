## Configuration

QuickSite reads its settings from environment variables. Every setting has a default in `./app/settings.php`, so the app runs even when no variables are set.

### The `.env` file

`.env.example` is the template, and it's committed to your project. `composer create-project` copies it to `.env`; if you cloned the project instead, copy it yourself:

```bash
$ cp .env.example .env
```

Edit `.env` to change any value. It's optional and git-ignored, so **never commit it**. It's the place for your passwords and other secrets.

Values come from these places, in this order of priority:

1. Real environment variables (for example from your server, CI or Docker)
2. The `.env` file, which never overrides a variable that's already set
3. The defaults in `./app/settings.php`

In production, you can skip the `.env` file and set real environment variables.

### Available settings

| Variable | Default | What it does |
| --- | --- | --- |
| `ENVIRONMENT` | `development` | Set to `production` to hide error details and turn off Doctrine dev mode. |
| `LOG_ERRORS` | `false` | Log errors caught by the error middleware. |
| `LOG_ERRORDETAILS` | `false` | Include error details in those logs. |
| `LOGGER_NAME` | `quick-site` | Monolog channel name. |
| `LOGGER_PATH` | `logs/app.log` | Log file, relative to the project root. In Docker, logs go to the container output instead. |
| `DB_DRIVER` | `pdo_mysql` | Doctrine DBAL driver. |
| `DB_HOST` | `db` | Database host. `db` is the Docker service; use `127.0.0.1` without Docker. |
| `DB_NAME` | `quick_site` | Database name. |
| `DB_PORT` | `3306` | Database port. |
| `DB_USER` / `DB_PASSWORD` | `user` / `secret` | Database credentials. |
| `DB_CHARSET` / `DB_COLLATION` | `utf8mb4` / `utf8mb4_unicode_ci` | Connection character set and collation. |
| `MAIN_ROUTE` | _(empty)_ | Prefix for the website routes. |
| `API_ROUTE` | `/api` | Prefix for the API routes. |
| `TRAILING_SLASH` | `false` | `false` removes trailing slashes, so `/about/` and `/about` match the same route. |
| `SESSION_NAME` | `quicksite_session` | Session cookie name. |
| `SESSION_AUTO_REFRESH` | `true` | Extend the session on every request. |
| `SESSION_LIFE` | `30 minutes` | Session lifetime. |
| `VIEWS_PATH` | `src/Views` | Twig templates directory. |
| `VIEW_CACHE` | `false` | A directory such as `cache/views` turns on the Twig cache. Recommended in production. |
| `DOCTRINE_ENTITY_DIRECTORY` | `src/Entity` | Where Doctrine looks for entities. |
| `DOCTRINE_ENTITY_NAMESPACE` | `App\Entity` | The entities' namespace. |

`.env.example` also has `APP_NAME`, `APP_VERSION` and `APP_SHORTNAME`, which you can read in your own code.

### Reading settings in your code

Use the `env()` helper to read any variable, with an optional default. Empty values count as not set.

```php
$apiKey = env('PAYMENT_API_KEY', 'test-key');
```

Read the parsed settings array from the container:

```php
$settings = $container->get('settings');
$dbName = $settings['db']['dbname'];
```

`base_path('logs/app.log')` gives you an absolute path inside the project.
