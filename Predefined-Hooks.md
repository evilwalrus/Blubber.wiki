# Predefined Hooks

### \_\_USER_AGENT\_\_
-----
_**Description**_: Captures and manipulates clients User-Agent header string.  This hook only gets hit when `require_user_agent` is `true` in the [[Available Options]].

##### *Parameters*

| Parameter     | Description                                              |
| ------------- | -------------------------------------------------------- |
| *user_agent*  | String containing user agent from client                 |

##### *Return value*

*BOOL*: `true` if it matches your requirements, `false` on not allowable

##### *Example*

```php
$app->on('__USER_AGENT__', function($user_agent) use ($app) {
    if ($user_agent == 'foo') {
        return true;
    }

    return false;
});
```

### \_\_ERROR\_\_
-----
_**Description**_: This hook is always fired when an error or exception occurs and is extremely useful for debugging errors.  It is called right before the error is sent to the client.

##### *Parameters*

| Parameter     | Description                                              |
| ------------- | -------------------------------------------------------- |
| *request_id*  | String containing the request ID of the last request     |
| *resource*    | URI of the request error                                 |
| *code*        | Typically the HTTP Status code of the error being issued |
| *message*     | Internal message describing error in summary             |

##### *Return value*

*VOID*: This hook does not require a return value.

##### *Example*

```php
$app->on('__ERROR__', function($request_id, $resource, $code, $message) use ($app) {
    ...
});
```