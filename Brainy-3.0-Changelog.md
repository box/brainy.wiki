## Breaking Changes

- The `template_dir`, `config_dir`, `compile_dir`, and `plugins_dir` methods have been removed. You should use the appropriate getters and setters instead.
- The various `getTags` methods were removed after never having been fully supported.
- The `eval` resource type will not support `base64` or `urlencode` encodings. These encodings encourage bad practices.
- `{assign}` attributes may no longer be passed to assignment shorthand
- Default template and plugin handlers are removed. Both must be explicitly referenced.
- Appending to arrays with `[]` is no longer allowed in templates.
- Smarty tags will no longer be allowed inside double quoted strings. `{"happened {counter} times"}`
- `instanceof` is no longer allowed from templates. `$foo instanceof Bar`
- Dynamically calling methods is no longer allowed. `{$foo->$bar()}`
- Using `{foreach}` on a non-array is now undefined.
- `$smarty.foreach.foo.key` is no longer allowed. Use the `foreach` key syntax instead.
- Resources must extend from `\Box\Brainy\Resources\Resource` in order to be registered.
- The `{section}` tag is finally removed. Use `{foreach}` instead.
- `default_resource_type` is removed. Its value is hard-coded as `"file"`.
- `escape_special_chars` no longer special-cases arrays
- Some escape types have been removed:
  - `mail`
  - `decentity`
  - `hexentity`
  - `nonstd`
- Passing attributes in assignment shorthand is no longer supported: `{$x = $y scope='root'}`
- Attribute-less assignment shorthand is removed. Use the shorter shorthand instead (`{$name='foo'}`).
  - `{assign name value='foo'}`
  - `{assign name 'foo'}`
- `Brainy->plugin_search_order` is removed. `Brainy::PLUGIN_FUNCTION` will always be loaded before `Brainy::PLUGIN_COMPILER`.
- Support for using functions and blocks inside double quoted strings is removed. `{$foo["bar_{counter}"]}`


### Smarty Variable

The following members are removed:

- `cookies`
- `get`
- `post`
- `env`
- `server`
- `session`
- `request`
- `current_dir`
- `const`
- `template_object`


### Some plugin types were removed

#### Filters

Filters, including the various methods and plugins, are now retired. We found very few usages of this feature through Github code search, and could not find any usages internally at Box through some serious grepping. There is a substantial amount of code in place for handling filters and removing it makes the project substantially lighter.

The following features are removed:

- `{setfilter}`
- `registerFilter()`
- `unregisterFilter()`
- `_get_filter_name()`
- `loadFilter()`
- `unloadFilter()`
- `setAutoloadFilters()`
- `addAutoloadFilters()`
- `getAutoloadFilters()`
- The `nofilter` flag


#### Block plugins

Block plugins (`Brainy::PLUGIN_BLOCK`) are removed. You should always use compiler plugins instead (`Brainy::PLUGIN_COMPILER`).

This also removes the `{textformat}` block plugin, which was deprecated in Brainy 2


#### Removed plugins

- `{textformat}`
- `|from_charset`
- `|spacify`
- `|to_charset`
- `|unescape`


### Namespacing

Brainy has been namespaced under the `\Box\Brainy` namespace. You should prefer this to using `require` or `include`.

#### Renamed Classes

<dl>

<dt>Smarty_Internal_Utility</dt>
<dd>\Box\Brainy\Compiler\BatchUtil</dd>

<dt>Smarty_Internal_Data</dt>
<dd>\Box\Brainy\Templates\TemplateData</dd>

</dl>


### Plugin Loading

#### Filter Plugins

Object plugin syntax is removed:

```php
// Neither of these will work:
$smarty->registerPlugin('filter', 'foo', [new MyObject, 'methodName']);
$smarty->registerPlugin('filter', 'foo', ['MyObject', 'staticMethodName']);
```


#### Modifier Plugins

Object plugin syntax is removed:

```php
// Neither of these will work:
$smarty->registerPlugin('modifier', 'foo', [new MyObject, 'methodName']);
$smarty->registerPlugin('modifier', 'foo', ['MyObject', 'staticMethodName']);
```


#### Resource Plugins

Resource plugins will no longer be loaded using manipulation of the resource name and will instead require the use of a fully qualified name. E.g.:

```php
<?php

$smarty->addPluginsDir('/foo/bar');
$smarty->display('myresourceplugin:{"foo"}'); // Will no longer work!


$this->smarty->registerResource(
    'myresourceplugin',
    new \My\App\BrainyPlugins\MyResourcePlugin()
);
$smarty->display('myresourceplugin:{"foo"}'); // Will work!

```

### Removal of the config system

Template config has grown wild and is largely unused and unmaintained. The system has been removed.


## Performance Improvements

- `{rdelim}` and `{ldelim}` now generate static values
- `$smarty` lookups are better-optimized for their use cases


## Planned Changes

- Ban the use of superglobals in templates (`allow_super_globals`).

### Block simplification

- `{block}` shorthand is removed: `{block 'name'}`
- The `hide`, `prepend`, and `append` flags are removed.
- If a `{block}` is encountered and the template is not a parent of another template (i.e., no template is `{extends}`-ing it), a syntax error will be raised.