## Removed Features

- Inline and arbitrary PHP is disallowed for security reasons.
  - PHP tags: `<?php ?>`
  - Shorthand PHP tags: `<? ?>`
  - ASP tags: `<% %>`
  - PHP blocks: `{php}`
  - `{eval}`
  - `{include_php}`
- Caching backends are removed (MySQL, Memcached).
- `nocache` is hard-coded to `true`. Caching in Brainy is strictly compilation, with few exceptions.
- `{insert}` (a deprecated Smarty feature) is removed.
- `{fetch}` is removed as it can result in unforeseen performance and security issues.
- `{debug}` is removed as it can reveal sensitive information.
  - URL-based debugging
  - Debugging template
- PHP template resources are removed: `$smarty->fetch('php:my_php_file.php')`

### Removed Syntax

- Assignment to members of the `$smarty` object using `=`: `{$smarty['foo']=$bar}`
- Assignment to variables using `=` with attributes: `{$foo->bar=$zip scope="global"}`
- Convert scalars to arrays and append using `=`: `{$foo='not an array'}{$foo[]='trololo'}`
- Access to static classes from templates (all occurrences of the `::` operator)
- Backticks in double-quoted strings no longer function like curly braces in double-quoted PHP strings.
- Variable variable member lookups: `$x.$y` now means `$vars['x'] . $vars['y']` rather than `$vars['x'][$vars['y']]`


## Added Features

- `stripwhitespace` filter: This functions similarly to `trimwhitespace`, but does not strip HTML comments and does not account for HTML elements like `<pre>` or `<textarea>`. For many applications, these features are not necessary and using `stripwhitespace` instead of `trimwhitespace` can greatly improve performance.
- The `Smarty` class has a `safe_lookups` member that gives control over Brainy's behavior when an undefined variable or array value is accessed.
