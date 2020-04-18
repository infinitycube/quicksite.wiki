## Using Twig Templates

To render with Twig, we need to add Twig Middleware to the routes or route groups. By default all routes defined in the `App\Controllers\RoutingController` function `site` (Front End) (File : `./src/Controllers/RoutingController.php`) have twig middleware enabled. If you need use Twig templates on other routes then you should add Twig Middleware.

```php
$app->group(
        '/other-route',
        OtherRouteGroupController::class . ':route'
    )->add($container->get('viewMiddleware'));
```

or

```php
app->get(
        '/other-route',
        OtherRouteController::class . ':route'
    )->add($container->get('viewMiddleware'));
```

You may now use the Tiwg rendering in your `route` function

```php
return $this->container->get('view')
            ->render(
                $response,
                'twig.template',
                $dataForTemplate
            );
```

Your Twig Templates should be in `./src/Views`. For more information on twig, you may visit the [Twig Documentation](https://twig.symfony.com/).
