## Breaking Changes

There are a number of breaking changes in Brainy 2.1 that you should be aware of:

- The default charset is hard-coded to `'UTF-8'`. ISO-8859-1 will no longer be supported. This applies to all function parameters where a charset is accepted.
- The `{mailto}` plugin, which has been deprecated since Brainy 1.0, has been removed.
- Brainy will no longer define a `DS` constant and will not use an existing `DS` constant if one is defined.
- `$smarty->registerClass()` and `$smarty->registered_classes` have been removed after being a no-op.
- `Smarty::COMPILECHECK_CACHEMISS` (and its usages) have been removed after being a no-op.
- All stream support has been removed. This functionality has only ever been half-supported and has been quite bad.
- `assignByRef()` (and `SmartyBC`'s `assign_by_ref`) have been removed after being deprecated.
- `appendByRef()` (and `SmartyBC`'s `append_by_ref`) have been removed after being deprecated.
- `$smarty->use_include_path` has been removed after being deprecated.
- Ambiguous resource support has been removed.
- `$smarty->disableSecurity()` has been removed.
- Various `createData()` methods have been removed.
- The `Smarty_Data` class has been removed.
- `{strip}` now removes whitespace more aggressively around HTML entities.
- `{html_image}` will now throw an exception instead of a notice if a `file` argument is not provided.


### Removed Constants

The following constants are removed:

- `SMARTY_RESOURCE_CHAR_SET`: Use `Smarty::$_CHARSET` instead.
- `SMARTY_RESOURCE_DATE_FORMAT`: Use `Smarty::$_DATE_FORMAT` instead.
- `Smarty::CLEAR_EXPIRED`: This was no longer used.


### Smarty_Security Changes

- The `$smarty->security_class` will be removed.
- The `enableSecurity()` method will now only accept objects that extend from `Smarty_Security`. Strings will not be permitted.

### Statements Cannot Be Used As Expressions

Statements may no longer be used where expressions are expected.

```smarty
{if $x=true}{/if} {* Banned! *}
{$x=true}{if $x}{/if} {* Do this instead *}

{$x=5}{while $x=$x-1}{/while} {* Banned! *}
{$x=4}{while $x}{$x=$x-1}{/while} {* Do this instead *}
```


### Error Muting

Error muting and all supporting methods will be removed:

- `Smarty::$_previous_error_handler`
- `Smarty::$_muted_directories`
- `Smarty::mutingErrorHandler()`
- `Smarty::muteExpectedErrors()`
- `Smarty::unmuteExpectedErrors()`

### Template Inlining

The `inline` attribute on the `{include}` function and the `Smarty::merge_compiled_templates` value will no longer have any effect if the template in question is dynamically included.

```smarty
{include file="foo/bar.tpl" inline} {* Might work *}
{include file="foo/".$foo.".tpl" inline} {* Will definitely not be inlined *}
{include file="foo/$foo.tpl" inline} {* Will definitely not be inlined *}
{include file="foo/{$foo}.tpl" inline} {* Will definitely not be inlined *}
```

`$smarty->merge_compiled_includes` and `$smarty->inheritance_merge_compiled_includes` will both also have these rules without the `inline` argument.

These changes are being made to help eliminate `eval()` calls in the Brainy codebase, which cannot be done without eliminating this dynamic functionality.
