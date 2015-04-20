# Initialization Options

Blubber can be initialized and referenced a number of ways from within the app.

## Currying

Currying is done by use of the keyword `use` with the name of the Blubber object:

```php
$app = new \Blubber\App(...);

$app->route('/foo', function() use ($app) {
    $app->get(function($request, $response, $params) {
        ...
    });
});
```

## Get an Instance

You can also grab the current instance of Blubber, rather than currying:

```php
$app = new \Blubber\App(...);

$app->route('/foo', function() {
    $app = \Blubber\App::getInstance();
    $app->get(function($request, $response, $params) {
        ...
    });
});
```

## Extending the App Class

You can also extend the main \Blubber\App class directly, and just use `$this` to reference the App object.
