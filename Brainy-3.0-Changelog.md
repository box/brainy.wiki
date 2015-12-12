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
- Changes to the `{capture}` function
 - It now supports setting the `name` or `assign` attribute, but not both. Setting both will throw a compiler exception.
 - `$smarty.capture.default` is only populated when `assign` is not set: `{capture}foo{/capture}{$smarty.capture.default}`. Using `$smarty.capture.default` when `assign` is used is a relatively obscure and unused feature and increases the application's memory footprint and decreases performance.
- `{foreach}` no longer has shorthand because it's insane: `{foreach [9,8,7,6,5,4,3,2,1,0] x y foo}`
- `Security` class changes
 - `Security::$trusted_uris` and `Security::isTrustedURI()` are removed. They were only used by `{html_image}`, which was deprecated and now removed. Templates shouldn't be able to make outbound requests, anyway, that's insane.
 - `allow_super_globals` is removed. Don't do that.
 - The concept of secure directories is removed.
- Tags with modifiers and attributes are not supported: `{foo |x|y:'foo' attr='why would you do this'}`
- Because of changes to the way values are handled, `Brainy::$enforce_modifiers_on_static_expressions` is now always set to the equivalent of `false`.
- The semantics for `{function}` have completely changed. While the new behavior is almost entirely compatible with existing code, there are changes which may be breaking. See [the article on custom functions in Brainy 3 for more](Custom-Functions-in-Brainy-3).
- Brainy instance members are no longer available as pass-throughs on template objects: `$brainy->createTemplate('eval:foo')->escape_html !== $brainy->escape_html`. Just use the members on the Brainy object instead.
- The `extends` resource type is removed, since it served no discernible purpose.
- Changes to the `{block}` function
 - The `append` and `prepend` options are removed, as they introduce potential issues with recursion.
 - The `hide` option is removed, since it only nullifies the content of the `{block}`. There is no clear use case for this option.
 - `$smarty.block.parent` is removed. It's unclear what anyone was thinking when they implemented this. It's also unclear what happens if you use both `$smarty.block.parent` and `$smarty.block.child` in the same set of inherited templates, but the outcome is almost certainly going to be bad.
 - Previously, using `$smarty.block.*` inside a block would trigger the block to override its child. Now, a new argument must be explicitly passed to force the block to override its child: `{block name="foo" force}`
- `Brainy::COMPILECHECK_CACHEMISS` is removed.
- `$brainy->error_unassigned` is removed. Use safe lookups instead.
- `$brainy->merge_compiled_includes` and `$brainy->inheritance_merge_compiled_includes` are removed. Inlining will be done automatically where appropriate going forward.


### Array Assignment Changes

Values that are deep-assigned into arrays will not persist into parent scopes, with some exceptions. Consider the following code:

```smarty
{* parent.tpl *}
{$var = ['foo' => 'bar']}
{include file='child.tpl'}
{$var.foo}

{* child.tpl *}
{$var.foo = 'hello'}
```

In Brainy 2, the output would be `hello`. In Brainy 3, the value would be `bar`. Variables are no longer wrapped in objects in Brainy 3, meaning that arrays are copied instead of referenced (the default in PHP). The child template operates on a copy of the array in `$var`.

The following are examples of where this may not apply:

- The array was passed to Brainy as a reference
- `Brainy::$default_assign_scope` is set to something like `Brainy::SCOPE_ROOT`
- The assignment is done on a scope that is not `Brainy::SCOPE_LOCAL`
- The `{include}` includes a `scope=''` parameter

More cases may exist.


### Assigned Data Changes

Creating a linked scope system is slow in PHP due to the way arrays work. This means that when a variable is assigned in an outer scope, it is copied into all child scopes. Previously, this copy process happened on the fly, leading to the following output:

```php
$b = new Brainy();
$b->assign('foo', 'foo');
$t = $b->createTemplate('eval:{$foo}{$bar}');
$t->assign('bar', 'bar');
$b->clearAllAssign(); // Clear the Brainy scope
$t->display(); // bar
```

Now, copies happen at the time the objects are initialized. The output above would be `foobar` instead of `bar`.

If `clearAllAssign()` is called on a template object, the template will simply inherit its parent's content.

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

This also removes the `{textformat}` block plugin, which was deprecated in Brainy 2.


#### Removed plugins

- `{html_image}`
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
- `{capture}` performs half as much operations as in Brainy 2
- `{for}` and `{foreach}` loops generate much more succinct and performant code
- `{include}` involves fewer steps to render a sub-template, resulting in performance improvements in many cases
- Templates that use lots of variables perform fewer allocations overall, leading to better memory usage and faster runtimes
- Some lookups are compiled statically, improving the performance of variable lookups
- Assignments within templates (via `{assign var="x" value=$foo}` or `{$x = $foo}`) bypass certain abstractions, resulting in better runtimes
- The wrapper around variables has been removed, leading to a substantial decrease in garbage collection for variable-heavy templates.

## Other Changes

- `{extends}` can be passed any expression for its `file` argument, rather than just static values like in Brainy 2 and Smarty.