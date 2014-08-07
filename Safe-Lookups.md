One of Brainy's unique features is the `$safe_lookups` member on the `Smarty` class. This member prevents errors from being thrown when an undefined value is requested from an array. For instance, normally Brainy will generate code that looks similar to the following:

```php
<?php
// {$var.foo.bar}
echo $smarty_template->variables['variable']->value['foo']['bar'];
```

This can cause issues in some setups, though, especially in environments that are sensitive to errors. If `$variable` contains `array('not_foo'=>'value')`, the lookup in the code above can fail in a number of ways. This is potentially undesirable.

The `$safe_lookup` property will cause Brainy to generate code that prevents these failures from occurring. It wraps the lookup in a safety test, and will return an "empty" value when the lookup fails:

```php
<?php
// {$var.foo.bar}
$var = variable_lookup($smarty_template->variables, 'variable')->value;
$foo = member_lookup($var, 'foo');
echo member_lookup($foo, 'bar');
```

Note that the above is simply pseudocode, and is much less readable in the actual generated code.

Additionally, a "warn mode" can be enabled, which will call `trigger_error()` to log a warning when an undefined member is accessed, while still using the safe behavior.


## Enabling Safe Lookups

Simply set the `$safe_lookups` property to `Smarty::LOOKUPS_SAFE`:

```php
<?php
$brainy = new Smarty();
$brainy->safe_lookups = Smarty::LOOKUP_SAFE;
// $brainy->safe_lookups = Smarty::LOOKUP_SAFE_WARN; // alternatively, enable warnings
```


## Exceptions

There are a few exceptions to the normal behavior defined above. Lookups will not be made safe for `isset()` or `empty()`:

```php
<?php
// {if isset($var.foo)}We found {$var.foo}{/if}
$var = variable_lookup($smarty_template->variables, 'variable')->value;
if (isset(member_lookup($var, 'foo'))) {  // Syntax error!
    // ...
}
```

Because `isset()` and `empty()` are not really functions (and providing direct access to the undefined members is *desirable*), the lookups remain unchanged.
