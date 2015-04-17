# Route Helpers

There are a few methods that can be chained to `route()` in order to fully customize it.

| *Method*                       | *Arguments*                                                          | *Description*                                                                                                                        |
|--------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `versions(array version_list)` | `version_list` is an array of acceptable versions.                   | See: [[Versioning your API]]                                                                                                         |
| `name(mixed new_name)`         | `new_name` can either be an integer or string to identify the route. | Names the referenced route.  This currently has no use, but the information may be passed to hooks and error handlers in the future. |