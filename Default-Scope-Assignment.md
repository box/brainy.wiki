In Smarty 2, all assignments are global. In other words, there is a single scope and any time a variable is assigned, it goes into the global scope.

In Smarty 3, all assignments default to a "local" scope. This means that attempting to access the variable outside of the scope in which it was defined will throw an error (just as it would in other languages, like PHP). This may make it difficult or impossible to upgrade from Smarty 2 to Smarty 3. Additionally, it may make it difficult to write certain types of tests for a template.

Brainy introduces a feature which allows the developer to explicitly define the default scope which should be used to assign variables:

```php
<?php
$smarty = new Smarty();
// Set the default scope to the root scope
Smarty::$default_assign_scope = Smarty::SCOPE_ROOT;
```

Note that if the scope of a variable is explicitly defined, such as with `assignGlobal()`, by passing a `$scope` argument to `assign()`, or using the `scope` attribute on the `{assign}` function, the explicitly defined scope takes precedence.


## Example

Consider the following template:

```smarty
{* template.tpl *}
{capture assign="captured"}Captured value!{/capture}
{assign var="assigned" value="Assigned value!"}
```

```php
<?php
$smarty = new Smarty();
$smarty->fetch('template.tpl');

$smarty->getTemplateVars('captured'); // returns `null`
$smarty->getTemplateVars('assigned'); // returns `null`
```

```php
<?php
$smarty = new Smarty();
// Set the default scope to the root scope
Smarty::$default_assign_scope = Smarty::SCOPE_ROOT;
$smarty->fetch('template.tpl');

$smarty->getTemplateVars('captured'); // returns "Captured value!"
$smarty->getTemplateVars('assigned'); // returns "Assigned value!"
```

## Effects

The following are affected:

- `Smarty->assign()`, or any `assign()` method on a class that extends `Smarty_Internal_Data`.
- `{assign}`
- `{append}`
- `{call}`, when using the `assign` attribute
- `{capture}`
- `{counter}`, when using the `assign` attribute
- `{cycle}`, when using the `assign` attribute
- `{function}`, when using the `assign` attribute
- `{html_checkboxes}`, when using the `assign` attribute
- `{html_radios}`, when using the `assign` attribute
- `{include}`, when using the `assign` attribute
- `{math}`, when using the `assign` attribute
- `{html_checkboxes}`, when using the `assign` attribute
- `{textformat}`, when using the `assign` attribute

This does NOT have an effect on `{section}`, `{for}`, `{foreach}`, `{while}`, or any other type of loop.