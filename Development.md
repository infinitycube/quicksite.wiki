## Development with QuickSite

Before you start developing, it helps to understand how QuickSite organizes its directories and files.

### App Directory

The app directory `./app/` is where the Slim 4 app bootstraps. Avoid placing your project files in this directory. These are the files you may need to change:

#### settings.php

All settings, such as the database, logger, Twig, Doctrine and sessions, are built here from environment variables. You normally change values in your `.env` file rather than in this file. See [Configuration](./Configuration).

#### middlewares.php

When you need a global middleware added to your Slim app, add it here. Body parsing (JSON, form data and XML), routing, error handling and trailing-slash middlewares are already added.

#### dependencies.php

Add the dependencies your classes need here. The Monolog `LoggerInterface`, the Doctrine DBAL `Connection`, the Doctrine `EntityManagerInterface` (also available as `EntityManager`) and `PDO` are already added.

PHP-DI autowires constructors, so a class can ask for any of these by type:

```php
public function __construct(private EntityManagerInterface $em)
{
}
```

#### providers.php

Labeled providers are added to the container in this file. The Twig view (`view`), the Twig middleware (`viewMiddleware`), the session middleware (`sessionMiddleware`) and the session helper (`session`) are already here. Middlewares that aren't needed globally can be added here with a label.

#### routes.php

Major route groups go in this file. An `/api` route group handles every route that starts with `/api`, like `/api/get/users`. A default route group handles all other routes, usually the website front end, like `/about-us` or `/contact-us`. You can change both prefixes with `API_ROUTE` and `MAIN_ROUTE`.

#### Other files

`container.php`, `app.php`, `build.php`, `bootstrap.php`, `console.php` and `helper.php` wire the app together. You don't normally need to edit them. `build.php` returns the configured app without running it, which is what the tests use.

### Public Directory

Place your CSS, JavaScript and images in this directory, preferably in sub-directories. Don't edit `index.php` or `.htaccess`.

### Source Directory

Store all your project files in this directory and its sub-directories. The source directory uses `namespace App`. These directories are created inside it for specific purposes:

#### Entity Directory

All ORM entities go in this directory, and each one's namespace line should be `namespace App\Entity;`. For more details, see [Using Doctrine ORM](./Doctrine).

#### Views Directory

QuickSite uses the Twig template engine, and all Twig templates go in the Views directory. You can find more details in [Using Twig Templates](./Twig).

#### Migrations Directory

Leave this directory alone. It's where the Doctrine Migrations command-line tool saves the schema migrations it generates. Read more in [Using Doctrine Migrations](./Migrations).

#### Controllers Directory

Put your route controllers in the Controllers directory. You can create sub-directories to group classes for one feature, as the example `Todo` directory does.

You can create new directories in `./src` to organize your code, but don't remove the directories above.

### Tests Directory

`./tests` holds the PHPUnit tests, split into `Unit` and `Feature` suites, with the namespace `Tests`. See [Testing](./Testing).

### QuickSite Console

QuickSite has a small command-line tool, `quicksite`, in the project root.

```bash
$ php quicksite list
$ php quicksite make:migration       # create an empty migration
$ php quicksite make:migrationdiff   # create a migration from entity changes
```

Its commands live in `./cli`.

## Multiple QuickSite Projects on Docker

In 2.0, the containers don't have fixed names. Docker Compose names them after the project folder, so two QuickSite projects no longer clash on container names.

They do clash on **ports**: each project wants `8080` (site), `9191` (phpMyAdmin) and `3306` (MySQL) on your machine. To run two projects at the same time, change the host side (the first number) of the ports in one project's `docker-compose.yml`:

```yaml
services:
  site:
    ports:
      - 8081:8080
  db:
    ports:
      - "3307:3306"
  phpmyadmin:
    ports:
      - 9192:80
```

You don't need to change `DB_HOST`: inside Docker, the site always reaches its own database as `db`.

You can reach us with any issues or suggestions. We're always happy to help.

Happy Coding :)
