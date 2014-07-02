Caching is a technique used by Brainy to improve the performance of template rendering times. Rather than parsing and rendering every template every time `fetch()` or `display()` is called, Brainy creates an optimized PHP version of each template on the first render, stores the compiled version, and uses the optimized code on each subsequent render. This has a very significant positive impact on performance.

Unlike Smarty, Brainy uses a one-step caching process. This means that Brainy does not feature a `nocache` attribute on many functions, and data passed to the template is not saved between requests. "Caching" and "compiling" are merged into the same step, and it behaves transparently: a "cached" template will have the same behavior when it is requested whether it is cached or not.


## Set Up Caching

The most basic way to set up caching in Brainy is to set the `Smarty::$caching` member.

```php
<?php
$brainy = new Smarty();
$brainy->caching = Smarty::CACHING_LIFETIME_CURRENT;
$brainy->display('my_template.tpl');
```

The acceptable values for `Smarty::$caching` are the following:

- `false`: Disables caching
- `Smarty::CACHING_OFF`: Disables caching
- `Smarty::CACHING_LIFETIME_CURRENT`: Caches templates for `Smarty::$cache_lifetime` seconds (defaults to one hour)
- `Smarty::CACHING_LIFETIME_SAVED`: Caches templates for `Smarty::$cache_lifetime` seconds (defaults to one hour), but uses the value of `Smarty::$cache_lifetime` from when the template was generated rather than its current value. It may, for instance, have been changed.


### Compile Check

By default, Brainy will check each of your templates when they are requested to see whether the template has changed since the cached version was generated. This means that you can develop your templates without needing to worry about an old, cached version being sent to the browser.

In production, however, template files should not change. In this case, there is a significant amount of overhead required to check whether the templates have changed or not. In this case, it is best to make sure `Smarty::$compile_check` is set to `false`.

```php
<?php
$brainy = new Smarty();
$brainy->caching = Smarty::CACHING_LIFETIME_CURRENT;
// Only enable `compile_check` when not in production.
$brainy->compile_check = !defined('IS_PRODUCTION');
$brainy->display('my_template.tpl');
```


### Clearing the cache

You can manually clear the cache by clearing the directories listed in `Smarty::$cache_dir` and `Smarty::$compile_dir`. You can also do this programmatically by doing the following:

```php
<?php
$brainy = new Smarty();
$brainy->caching = Smarty::CACHING_LIFETIME_CURRENT;

// Clear a single file in the cache.
$brainy->clearCache('my_template.tpl');

// Clear the whole cache.
$brainy->clearAllCache();
```
