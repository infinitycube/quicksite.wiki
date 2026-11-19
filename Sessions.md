## Using Session

QuickSite uses [Slim Session](https://github.com/bryanjhv/slim-session) package from [Bryan Horna](https://bryanjhv.github.io/). The main components to this package are a Session Middleware and Session Helper. Both the Session Middleware and Session Helper are available within the container.

To access the Session Middleware you need to get it from container,

```php
$container->get('sessionMiddleware');
```

And to access the Session Helper,

```php
$session = $container->get('session');
```

To start a session, you need to add the Session Middleware to a Routing Group or a Route.

```php
$app->group(
        '/other-route',
        OtherRouteGroupController::class . ':route'
    )->add($container->get('sessionMiddleware'));
```

or

```php
$app->get(
        '/other-route',
        OtherRouteController::class . ':route'
    )->add($container->get('sessionMiddleware'));
```

The example `/about` page in `RoutingController` uses this middleware to show when you last visited it.

You can now use the Session Helper in your controller.

```php
$session = $this->container->get('session');
```

To set a session value.

```php
$session->sessionKey = "Value to be stored";
```

You can check if a session key exists by,

```php
$sessionKeyExists = $session->exists('sessionKey'); //boolean
```

You can access a session data with its key,

```php
$valueFromSession = $session->get('sessionKey');
```

The session cookie name and lifetime come from `SESSION_NAME`, `SESSION_AUTO_REFRESH` and `SESSION_LIFE`. See [Configuration](./Configuration).

You can find more information on the [Slim Session package GitHub page](https://github.com/bryanjhv/slim-session)
