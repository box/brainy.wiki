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
- Uncompiled resources are removed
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
- The `fetch()` and `display()` methods have fewer arguments.
  - `$parent` is removed. It was only used for internal purposes and testing.
  - `$display` is removed. Use the `display()` method instead.
  - `$merge_tpl_vars` is removed. It was only exposed for internal purposes.
- The `createTemplate()` method has a different prototype.
  - The `$do_clone` parameter is removed. Create a new instance of Brainy instead.
  - Data can no longer be optionally passed as a different parameter. This was never a documented or fully-supported feature (i.e., you could not specify `$data` and also all other parameters).
  - `$parent` can no longer be specified as the second parameter.
- Changes to the left and right delimiter characters will not be reflected in compiled templates. You shouldn't be changing these values dynamically, anyway, that's crazy.
- Tags are no longer allowed in expressions: `{$x + {counter}}`
- Support for modifiers on closing tags is removed: `{foo}{/foo|bar}`
- Variable method calls are no longer allowed
 - `$foo->{$bar}`
 - `$foo->$bar`
 - `$foo->bar{$baz}`
- `{else if $expr}` is now a syntax error. Use `{elseif $expr}` instead.
- Composed variable variables are removed: `$foo{$bar}zap`
 - Note that variable variables are still available: `${$bar}`
- Variable properties are removed: `$foo@prop`. Use `$smarty.foreach.loopname.prop` instead.
- Some operators were removed:
 - `is not div by`
 - `is odd by`
 - `is even by`
 - `is not odd by`
 - `is not even by`
 - `is not even`
 - `is not odd`

### Scope Behavior

Previously, the `Smarty` object was itself a sort of template. This is no longer the case, though a `Brainy` instance does implement template data methods (`assign()`, `getTemplateVar()`, etc.). There are some changes that should not impact most applications, but may cause issues in certain configurations.

In the old system, the root scope of a template was a common root scope shared by all templates created using a `Smarty` instance. This was the same scope that calling `assign()` on a `Smarty` instance would assign to. Now, templates create a copy of the `Brainy` instance's scope at the time the template is created.

```php
<?php

// Old setup:
$foo = new Smarty();
$foo->assign('a', 'b');
$tpl = $foo->createTemplate('eval:{$a}{$c}');
$tpl->assign('c', 'd');
$foo->clearAllAssign();
$tpl->display(); // d

// New setup:
$foo = new Brainy();
$foo->assign('a', 'b');
$tpl = $foo->createTemplate('eval:{$a}{$c}');
$tpl->assign('c', 'd');
$foo->clearAllAssign();
$tpl->display(); // bd
```

Notice in the new system, the value of `$a` is not cleared. This is because a copy of `$foo`'s scope was created when the template was created.

If you do not call `fetch()` or `display()` more than once, and/or you do not use `createTemplate()` directly, this should not affect you in any meaningful way.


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

<dt>Smarty</dt>
<dd>\Box\Brainy\Brainy</dd>

<dt>SmartyBC</dt>
<dd>\Box\Brainy\SmartyBC</dd>

<dt>Smarty_Resource</dt>
<dd>\Box\Brainy\Resources\Resource</dd>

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