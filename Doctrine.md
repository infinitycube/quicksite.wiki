## Using Doctrine ORM

QuickSite is pre-configured with Doctrine ORM and Doctrine migrations. You can persist the data to the configured database and retrieve it through Doctrine ORM.

_It is recommended that you have knowledge of working with Doctrine ORM_

### Getting Started with Doctrine ORM

First step is to create an Entity class. Under QuickSite scaffolding, all entities should be in `./src/Entity` directory, and it should have namespace `App\Entity`.

An Entity is a php class as below. _(This file is included in the scaffolding as an example)_

```php
<?php

declare(strict_types=1);

namespace App\Entity;

use Doctrine\ORM\Mapping as ORM;

/**
 * @ORM\Entity
 * @ORM\Table (name="todo")
 */
class Todo
{
    /**
     * @ORM\Id
     * @ORM\Column(type="integer")
     * @ORM\GeneratedValue
     */
    protected $id;

    /**
     * @ORM\Column(length=256)
     */
    protected $task;

    /**
     * @ORM\Column(type="boolean", name="is_complete")
     */
    protected $isComplete = false;

    /**
     * Getters and Setters
     */
    public function getId()
    {
        return $this->id;
    }

    public function getTask()
    {
        return $this->task;
    }

    public function setTask(string $task)
    {
        $this->task = $task;
    }

    public function getStatus()
    {
        return $this->isComplete;
    }

    public function setStatus(bool $status)
    {
        $this->isComplete = $status;
    }
}

```

The Entity class have properties with _Docblock Annotations_ and getters and setters for the properties. The _Docblock Annotations_ helps Doctrine to identify various details about the entity. For example `@ORM\Entity` will let Doctrine know that the following class is a Doctrine Entity, likewise `@ORM\Table (name="todo")` will set the database table name to `todo`. On properties, `@ORM\Column(type="integer")` will identify as a table column with type `INT`. You can find more information about [Doctrine Mappings here](https://www.doctrine-project.org/projects/doctrine-orm/en/2.7/reference/basic-mapping.html).

When ever you make a change in an existing Entity or you created a new Entity, you need to update the database schema before you use the Entity in your application. Please see [Using Doctrine Migrations](./Migrations) to know more.

### Working with Entity Manager

For persisting data based on the mapped entity, the class must have an instance of the entity manager available. The class need to get the entity manager in its constructor, as below;

```php
// Declare entity manager
private $em;

public function __construct(
    Doctrine\ORM\EntityManager $em
)
{
    // Assign entity manager to class variable
    $this->em = $em;
}
```

#### Persisting a new data

Suppose we have an entity called `Country` which have properties `name` and `code`

```php
// Create new country object
$country = new Country();

// Use setter functions to add details
$country->setName('United States of America');
$country->setCode('us');

// Start a transacion
$this->em->persist($country);

// Write to database
$this->em->flush();

// Get ID of inserted data;
$id = $country->getId();
```

Note that data will be written to database only when you call `$entityManager->flush()` function.

#### Get all data

Just like a `SELECT * FROM table` you can get all data as an Entity array.

```php
$countries = $this->em->getRepository(':Country')
                ->findAll();
foreach ($countries as $country) {
    // Take country names to an array
    $cntrs[] = $country->getName();
}
```

#### Update Data

To update any stored data you should code somthing like below...

```php
// Get data you want to update
$country = $this->em->getRepository(':Country')
            ->findOneBy(array('code'=>'ae'));

// Update data
$country->setName('United Arab Emirates');

// Start a transacion
$this->em->persist($country);

// Write to database
$this->em->flush();

```

#### Remove Data

To remove data from database store...

```php
// Remove country with ID 7
$country = $this->em->find(':Country', 7);

// Start a transacion
$this->em->remove($country);

// Write to database
$this->em->flush();
```

These are some basic working knowledge on Doctrine ORM. You may visit [Doctrine ORM Home Page](https://www.doctrine-project.org/projects/orm.html) for more detailed information.
