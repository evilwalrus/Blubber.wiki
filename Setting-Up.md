# Setting Up

Creating an API shouldn't be a pain, and Blubber tries to alleviate some of that for you.  There are two different ways you can create your own API, either through direct OOP code, or through extending Blubber itself.

`\Blubber\App` takes two arguments; `$versions` (More information at [[Versioning your API]]), which is the allowable versions in the request URI (i.e., /v1/foo), and `$options`, which is a key/value array of options defined at [[Available Options]]

### Direct

```php
$versions = ['v1', 'v2'];
$options = [...];

$app = new \Blubber\App($versions, $options);
```

### Extending \Blubber\App

```php
class MyAPI extends \Blubber\App
{
    public function __construct($versions, $options)
    {
        // just like "super" in other languages
        parent::__construct($versions, $options);
    }

    ...
}

$app = new MyApi($versions, $options);
```