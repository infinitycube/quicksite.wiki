## Testing

QuickSite 2.0 comes with PHPUnit 13 and a set of example tests in `./tests`. None of them need a database, so they run anywhere.

```bash
$ composer test
```

With Docker:

```bash
$ docker compose run --rm site composer test
```

PHPUnit is configured in `phpunit.xml`. Tests run with `ENVIRONMENT=testing` and log to `logs/test.log`. Warnings, notices and deprecations fail the run, so problems show up early.

### Test suites

| Suite | Directory | What it tests |
| --- | --- | --- |
| Unit | `tests/Unit` | Single classes in isolation: the helpers, the `Todo` entity and `TodoController`. |
| Feature | `tests/Feature` | The real Slim app, sending requests to it in-process without a web server. |

Run one suite or one test:

```bash
$ composer test -- --testsuite Unit
$ composer test -- --filter TodoControllerTest
```

### Feature tests

Feature tests extend `Tests\Feature\AppTestCase`. It builds the full app from `app/build.php` (container, middlewares, routes and Twig) and gives you a `get()` helper:

```php
namespace Tests\Feature;

final class SitePagesTest extends AppTestCase
{
    public function testHomePageRenders(): void
    {
        $response = $this->get('/');

        $this->assertSame(200, $response->getStatusCode());
        $this->assertStringContainsString('Slim 4 Scaffolding', (string) $response->getBody());
    }
}
```

### Testing a controller without a database

`tests/Unit/Controllers/TodoControllerTest.php` shows how to test a controller that uses Doctrine: it passes a mocked `EntityManagerInterface` to the controller, so no MySQL server is needed.

```php
$em = $this->createMock(EntityManagerInterface::class);
$em->expects($this->once())->method('find')->with(Todo::class, 99)->willReturn(null);

$response = (new TodoController($em))->toggleTask($request, $response, []);

$this->assertSame(404, $response->getStatusCode());
```

Add your own tests in the same directories, with the namespace `Tests\Unit` or `Tests\Feature`, and with file names ending in `Test.php`.
