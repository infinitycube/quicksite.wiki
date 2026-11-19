## Using Twig Templates

To render with Twig, add the Twig middleware to the routes or route groups that need it. Routes defined in the `site` method of `App\Controllers\RoutingController` (the front end; file: `./src/Controllers/RoutingController.php`) already have the Twig middleware. To use Twig templates on other routes, add the Twig middleware to them.

```php
$app->group(
    '/other-route',
    OtherRouteGroupController::class . ':route'
)->add($container->get('viewMiddleware'));
```

or

```php
$app->get(
    '/other-route',
    OtherRouteController::class . ':route'
)->add($container->get('viewMiddleware'));
```

You can now render with Twig in your `route` method

```php
return $this->container->get('view')
    ->render(
        $response,
        'template.twig',
        $dataForTemplate
    );
```

Your Twig templates go in `./src/Views` (set by `VIEWS_PATH`). The example pages extend the shared layout `template/main.twig`, which loads Bootstrap 5.3 and Bootstrap Icons from a CDN and has `title`, `head`, `content` and `scripts` blocks you can fill in.

### Caching

Twig's cache is off by default. In production, set `VIEW_CACHE` to a directory, for example `VIEW_CACHE=cache/views`, to turn it on. See [Configuration](./Configuration).

### Using Vue (or another `{{ }}` library) in a template

Vue and Twig both use `{{ }}`. Wrap the Vue markup in `{% verbatim %}` so Twig outputs it unchanged and Vue can render it in the browser. The example `todo.twig` does this:

```twig
{% verbatim %}
<div id="app">
    <p>{{ message }}</p>
</div>
{% endverbatim %}
```

For more information on Twig, visit the [Twig documentation](https://twig.symfony.com/).
