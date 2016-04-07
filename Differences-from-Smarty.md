See the [Brainy 2.0 Changelog](Brainy-2.0-Changelog) for more information on changes.

# Upgrading from Smarty to Brainy

Smarty is most similar to Brainy 2.*. You should first look at the [Brainy 2.0 Changelog](Brainy-2.0-Changelog), then look at the [Brainy 3 Changelog](Brainy-3.0-Changelog) to upgrade to the latest.


# Incompatibilities

- Brainy is fully namespaced and cannot simply be `require()`d into a project. You should use Composer instead.
- Method and class names are different between the projects.
- Brainy requires PHP 5.4 and up, and requires the `mbstring` extension when not running on HHVM.


## Removed Features

- Inline and arbitrary PHP is disallowed for security reasons.
  - PHP tags: `<?php ?>`
  - Shorthand PHP tags: `<? ?>`
  - ASP tags: `<% %>`
  - PHP blocks: `{php}`
  - `{eval}`
  - `{include_php}`
- Caching is removed. Template compilation still exists.
- `{nocache}` is removed, as the `nocache` option is removed.
- `{insert}` (a deprecated Smarty feature) is removed.
- `{fetch}` is removed as it can result in unforeseen performance and security issues.
- `{debug}` is removed as it can reveal sensitive information.
  - URL-based debugging
  - Debugging template
- Many other plugins are removed.
- PHP template resources are removed: `$smarty->fetch('php:my_php_file.php')`


### Removed Syntax

- Assignment to members of the `$smarty` object using `=`: `{$smarty['foo']=$bar}`
- Assignment to members using `=` with attributes: `{$foo->bar=$zip scope="global"}`
- Convert scalars to arrays and append using `=`: `{$foo='not an array'}{$foo[]='trololo'}`
- Access to static classes from templates (all occurrences of the `::` operator)
- Backticks in double-quoted strings no longer function like curly braces in double-quoted PHP strings.
- Hexadecimal numbers are not supported.
- Many weird operators like `is not even by` are removed.
- Many magical syntax features are removed.


### Unsupported Features

- Loading templates relative to the current working directory is no longer supported.
