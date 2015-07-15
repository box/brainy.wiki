## WARNING

The caching layer described on this page is deprecated and was removed in [Brainy 2.0](Brainy-2.0-Changelog).


## Overview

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


## Multiple Caches

Some methods in Brainy accept `$cache_id` and `$compile_id` parameters. These allow you to store multiple cached and compiled versions (respectively) in their own cache files. This can be useful, for instance, when the template is fetched from a non-deterministic resource or the cached version of a template may be different due to a plugin.

```smarty
{* my_template.tpl *}
This is a template which might be different depending on some input.
{non_deterministic_plugin input=$foo}
```

```php
<?php
$brainy = new Smarty();
$brainy->caching = Smarty::CACHING_LIFETIME_CURRENT;
// In this case, crazyResourceHandler sometimes produces different output.
$brainy->register('crazyresource', 'crazyResourceHandler');

$input = someInputSource();
$brainy->assign('foo', $input);

// Passing $input as the cache_id will make sure the cached version stays the same for the input.
$brainy->display('crazyresource:my_template.tpl', $input);
// Passing $input as the compile_id will make sure the compiled version stays the same for the input.
$brainy->display('my_template.tpl', null, $input);

// Clear the version of my_template.tpl with the cache_id of $input
$brainy->clearCache('crazyresource:my_template.tpl', $input);
```

**Note:** In future versions of Brainy, cache and compile IDs will be combined into a single value.


## Custom Caching Implementation

Custom cache back-ends can be used to replace the default file cache backend. To add these, simply place a file named `cacheresource.cache_resource_name.php` (where `cache_resource_name` is the name of your backend) in your plugins directory. In the file, add a class which extends `Smarty_CacheResource_Custom`. For example:

```php
<?php

/**
 * Memcache CacheResource
 *
 * CacheResource Implementation based on the KeyValueStore API to use
 * memcache as the storage resource for Smarty's output caching.
 *
 * Note that memcache has a limitation of 256 characters per cache-key.
 * To avoid complications all cache-keys are translated to a sha1 hash.
 *
 * @package CacheResource-examples
 * @author Rodney Rehm
 */
class Smarty_CacheResource_Memcache extends Smarty_CacheResource_KeyValueStore {
    /**
     * memcache instance
     * @var Memcache
     */
    protected $memcache = null;
    
    public function __construct()
    {
        $this->memcache = new Memcache();
        $this->memcache->addServer('127.0.0.1', 11211);
    }
    
    /**
     * Read values for a set of keys from cache
     *
     * @param array $keys list of keys to fetch
     * @return array list of values with the given keys used as indexes
     * @return boolean true on success, false on failure
     */
    protected function read(array $keys)
    {
        $_keys = $lookup = array();
        foreach ($keys as $k) {
            $_k = sha1($k);
            $_keys[] = $_k;
            $lookup[$_k] = $k;
        }
        $_res = array();
        $res = $this->memcache->get($_keys);
        foreach ($res as $k => $v) {
            $_res[$lookup[$k]] = $v;
        }
        return $_res;
    }
    
    /**
     * Save values for a set of keys to cache
     *
     * @param array $keys list of values to save
     * @param int $expire expiration time
     * @return boolean true on success, false on failure
     */
    protected function write(array $keys, $expire=null)
    {
        foreach ($keys as $k => $v) {
            $k = sha1($k);
            $this->memcache->set($k, $v, 0, $expire);
        }
        return true;
    }

    /**
     * Remove values from cache
     *
     * @param array $keys list of keys to delete
     * @return boolean true on success, false on failure
     */
    protected function delete(array $keys)
    {
        foreach ($keys as $k) {
            $k = sha1($k);
            $this->memcache->delete($k);
        }
        return true;
    }

    /**
     * Remove *all* values from cache
     *
     * @return boolean true on success, false on failure
     */
    protected function purge()
    {
        return $this->memcache->flush();
    }
}
```

To use this backend, simply reference it in `Smarty::$caching_type`:

```php
<?php
$brainy = new Smarty();
$brainy->caching_type = 'memcache'; // This should be the name of your caching resource.
```
