<img src="./assets/quicksite-logo.svg" alt="QuickSite" width="200" />

_A Slim 4 scaffolding for creating web applications at lightning speed._

QuickSite lets you focus on application development while it takes care of the rest, like the database and view rendering. The scaffolding creates a project structure with an example application for your reference. Twig, a powerful template engine, helps you create templates to render pages. Doctrine ORM and DBAL handle the database, so your application doesn't need to talk to it directly.

**Current version: 2.0.0.** Version 2 requires PHP 8.4 and uses Doctrine ORM 3. If you have a 1.x project, see [Upgrading to 2.0](./Upgrading).

### What's included

| Package | Version |
| --- | --- |
| PHP | 8.4 or newer |
| Slim | 4.15 |
| PHP-DI | 7.1 |
| Twig (slim/twig-view) | 3.4 |
| Doctrine ORM / DBAL / Migrations | 3.8 / 4.6 / 3.9 |
| Monolog | 3 |
| Slim Session | 4.1 |
| phpdotenv | 5 |
| PHPUnit _(dev)_ | 13 |

The example pages use Bootstrap 5.3, and the Todo example app uses Vue 3. Both load from a CDN, so there's no front-end build step.

### Prerequisites

For working with QuickSite scaffolding, you need the following

- PHP 8.4 or newer _(not needed locally if you use Docker)_
- Composer installed on your machine
- Skill: Object Oriented PHP
- Skill: Twig Templating _(if you use Twig)_
- Skill: Doctrine ORM _(if you use Doctrine)_
- Docker with Docker Compose v2 _(if you need Docker as your server stack)_
- MySQL 8 / MariaDB Server _(if you are not using Docker)_

### Using QuickSite

[Setup Project](./Setup)  
[Configuration](./Configuration)  
[Development](./Development)  
[Using Twig Templates](./Twig)  
[Using Doctrine ORM](./Doctrine)  
[Using Doctrine Migrations](./Migrations)  
[Using Sessions](./Sessions)  
[Testing](./Testing)  
[Upgrading to 2.0](./Upgrading)
