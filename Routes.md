# Routes

At the heart of Blubber is the routing system.  Defining routes is easy, and takes a minimal amount of know how to get rolling.

### Basic Example

We want an API endpoint at `/v1/foo`

```php
$app = new \Blubber\App(['v1'], $options);

// endpoint now available at /v1/foo
$app->route('/foo', function() use ($app) {
});

$app->process();
```

### Example with URI parameters

We want an endpoint at `/v1/user` with a required param of `username` and an optional param of `action`

```php
$app = new \Blubber\App(['v1'], $options);

// endpoint now available like /v1/user/your_name(/delete)
$app->route('/user/!username/*action', function() use ($app) {
});

$app->process();
```

For descriptions of the route parameter meanings, see [[Route Patterns]].

When using required and optional parameters in route patterns, the required parameter must be the first in the list, followed by all optional parameters.  It is ultimately up to you to organize your route pattern in a RESTful manner.
