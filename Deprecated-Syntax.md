### Hash config variable lookups

Config variables should not be accessed using the hash syntax. Using the `$smarty.config` object is preferred instead.

This feature is deprecated to simplify the Brainy syntax.


### Nested tags

Tags should not be nested. Use assignments instead.

```smarty
{$foo.bar({counter})}
```

This feature is deprecated to discourage application logic from being added to templates.


### `=` operator assignment

Assignment using `=` is deprecated. Use assignments instead.

```smarty
{$foo="bar"}
```

This feature is deprecated to simplify the Brainy syntax.