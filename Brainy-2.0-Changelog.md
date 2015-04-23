## Breaking Changes

There are a number of breaking changes in Brainy 2.0 that you should be aware of:

### Defaults

- `|escape` is now required by default on all non-static values. If a value is already sanitized, you can use the new modifier `|unsafe_noescape`.


### Registered Objects

Registered objects and their associated syntax has been removed. Pass all values to templates explicitly using `assign()` or a similar method. The following methods have been removed:

- `registerObject()`
- `unregisterObject()`
- `getRegisteredObject()`

...and all associated `SmartyBC` methods.


### Caching

Caching was disabled in Brainy 1.0 and has been removed in Brainy 2.0. The following members have been removed from all public interfaces:

- `$cache_lifetime`
- `$force_cache`
- `$cache_id`
- `$cache_locking`
- `$locking_timeout`
- `$caching_type`
- `setCacheDir()`
- `getCacheDir()`
- `clearAllCache()`
- `clearCache()`
- `isCached()`
- `Smarty::CACHING_OFF`
- `Smarty::CACHING_OFF`
- `Smarty::CACHING_OFF`

`SmartyBC`'s interface has not changed, but relevant methods are now no-ops.

- `createTemplate` no longer has `$cache_id` in its signature.
- `$cache_id` in `fetch()` and `display()`'s signatures is a no-op. These were not removed to minimize large compatibility issues.
- The `caching` attribute on the `{include}` function is removed.

Removed classes:

- `Smarty_CacheResource` is removed.
- `Smarty_Template_Cached` is removed.
- `Smarty_CacheResource_Custom` is removed.
- `Smarty_CacheResource_KeyValueStore` is removed.
- `Smarty_Internal_CacheResource_File` is removed.


### Security

- The `{math}` plugin is removed.
- `$direct_access_security` is removed. Brainy's behavior is now the equivalent of having this member set to `true` (the old default).
- The `htmlall` mode for `|escape` is removed.


### Other

- `{strip}` has new [whitespace stripping rules](Whitespace-Stripping).
- The `display` argument to `fetch()` is a no-op. Use `display()` instead.
- The `$smarty` variable cannot be overwritten externally.

## New Features and Non-Breaking Changes

- `{capture}` functions are compiled directly, leading to much more highly-optimized compiled templated.
- The `no_output_filter` parameter is removed from `fetch()`, but due to a bug in Smarty 3 this parameter was never used.

### `{load}` and `{store}`

These two functions are used to help reduce the risk associated with `{capture assign="foo"}`. When using capture, sanitized data is stored in the same scope as unsanitized data. If this is inside a logic branch, it may store a sanitized value to the same variable that holds unsanitized values. This is dangerous and can lead to XSS vulnerabilities.

`{load}` and `{store}` eliminate this risk by placing captured data into an alternative scope that's designated exclusively for sanitized data.

```smarty
{* Previously... *}
{capture assign="my_var"}
  This data is {'sanitized & safe'|escape}.
{/capture}
...
{*
If there's a possibility that $my_var contains unsanitized data,
this code will result in a security vulnerability.
*}
{$my_var|unsafe_noescape} {* DANGEROUS! *}

{* Now... *}
{store to="my_var"}
  This data is {'sanitized & safe'|escape}.
{/store}
...
{load from="my_var"} {* If enforce_expression_modifier is used, this is safe! *}
```

### Strict Mode

Brainy 2 includes [Strict Mode](Strict Mode), which helps allow developers to decrease the security footprint of their applications.