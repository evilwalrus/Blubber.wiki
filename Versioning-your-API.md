# Versioning your API

At Blubber's core is a built-in versioning system, meaning it's easy for you to implement and deprecate versions into your API without being intrusive.

### Example

You already have an API create at version 1 (v1).  You're planning on introducing version 2 (v2), but you know that there may be some negative side-effects for users of the "v1" version.  The easiest way to alleviate this is to gracefully deprecate the older versions without affecting the usablility to the client.

Within your routes, you can define which versions the specified route is valid on.

```php
$app->route('...', function() {...})->versions(['v1','v2']);
```

The `versions()` method allows us to set the route to a specified list of versions it's valid upon.

Now, lets get ready for the upgrade to 2.0.  The main Blubber\App class allows us to do this easily.  All we have to do is call `deprecateVersion([...])` before we call `process()`:

```php
$app->deprecateVersion(['v1']);
```

Now when the client requests the route after this change, they will be greeted with a few upgrade headers or they will be forwarded with a 301 redirect to the newest version (v2).  This all depends on the configuration option `redirect_old_versions`.

After a given period of time to allow all clients to upgrade, you can go back to your code for the route and simple remove "v1" versions from the list of allowable versions in `->version(...)`.  If after this time period the client is still using the "v1" version, they will be met with a 403 Forbidden error.

**Note**: Not using `version()` on a route will simple allow it to be accessible on all versions defined at initialization.