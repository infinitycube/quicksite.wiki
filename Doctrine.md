## Using Doctrine ORM

QuickSite comes configured with Doctrine ORM 3 and Doctrine Migrations. You can save data to the configured database and read it back through Doctrine ORM.

_It's recommended that you know how to work with Doctrine ORM._

### Getting Started with Doctrine ORM

First, create an entity class. In QuickSite, all entities go in the `./src/Entity` directory and use the namespace `App\Entity`.

An entity is a PHP class like the one below. _(This file is included in the scaffolding as an example.)_

```php
<?php

declare(strict_types=1);

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

#[ORM\Entity]
#[ORM\Table(name: 'todo')]
class Todo
{
    #[ORM\Id]
    #[ORM\Column(type: 'integer')]
    #[ORM\GeneratedValue]
    protected ?int $id = null;

    #[ORM\Column(length: 256)]
    protected string $task = '';

    #[ORM\Column(name: 'is_complete', type: 'boolean')]
    protected bool $isComplete = false;

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getTask(): string
    {
        return $this->task;
    }

    public function setTask(string $task): void
    {
        $this->task = $task;
    }

    public function getStatus(): bool
    {
        return $this->isComplete;
    }

    public function setStatus(bool $status): void
    {
        $this->isComplete = $status;
    }
}
```

The class has typed properties with **PHP attributes**, plus getters and setters. The attributes tell Doctrine about the entity: `#[ORM\Entity]` marks the class as a Doctrine entity, and `#[ORM\Table(name: 'todo')]` sets the database table name to `todo`. On properties, `#[ORM\Column(type: 'integer')]` maps a table column of type `INT`. You can find more about [attribute mapping in the Doctrine documentation](https://www.doctrine-project.org/projects/doctrine-orm/en/current/reference/attributes-reference.html).

> **Coming from QuickSite 1.x?** Doctrine ORM 3 no longer reads DocBlock annotations such as `/** @ORM\Entity */`. Convert your entities to attributes as shown above. See [Upgrading to 2.0](./Upgrading).

QuickSite uses PHP 8.4's native lazy objects for Doctrine proxies, so Doctrine doesn't need to generate proxy class files.

Whenever you change an existing entity or create a new one, update the database schema before you use the entity in your application. See [Using Doctrine Migrations](./Migrations) to learn more.

### Working with the Entity Manager

To save data with a mapped entity, a class needs the entity manager. Ask for `EntityManagerInterface` in its constructor, and PHP-DI passes it in automatically:

```php
use Doctrine\ORM\EntityManagerInterface;

class CountryController
{
    public function __construct(private EntityManagerInterface $em)
    {
    }
}
```

The examples below use an entity called `Country`, with the properties `name` and `code`. Refer to entities by their class name, `Country::class`. The old `':Country'` short alias was removed in Doctrine 3.

#### Saving new data

```php
use App\Entity\Country;

// Create a new country object
$country = new Country();

// Use the setters to add details
$country->setName('United States of America');
$country->setCode('us');

// Tell Doctrine to track the new object
$this->em->persist($country);

// Write to the database
$this->em->flush();

// Get the ID of the inserted row
$id = $country->getId();
```

Data is written to the database only when you call `$this->em->flush()`.

#### Getting all data

Just like `SELECT * FROM table`, you can get all rows as an array of entities.

```php
$countries = $this->em->getRepository(Country::class)->findAll();

$names = array_map(fn (Country $country) => $country->getName(), $countries);
```

#### Updating data

To update stored data:

```php
// Get the row you want to update
$country = $this->em->getRepository(Country::class)->findOneBy(['code' => 'ae']);

if ($country === null) {
    // Not found: handle it, for example with a 404 response
}

// Update it
$country->setName('United Arab Emirates');

// Doctrine already tracks objects it loaded, so flush is enough
$this->em->flush();
```

#### Removing data

To remove data from the database:

```php
// Find the country with ID 7
$country = $this->em->find(Country::class, 7);

if ($country !== null) {
    $this->em->remove($country);
    $this->em->flush();
}
```

In Doctrine 3, `flush()` takes no arguments: it always writes every pending change.

### Using DBAL or PDO directly

For queries you'd rather write in SQL, ask for the Doctrine DBAL `Doctrine\DBAL\Connection`, or for `PDO`, in your constructor. Both are in the container.

```php
$rows = $this->connection->fetchAllAssociative('SELECT * FROM todo WHERE is_complete = ?', [0]);
```

That covers the basics of Doctrine ORM. Visit the [Doctrine ORM home page](https://www.doctrine-project.org/projects/orm.html) for more detailed information.
