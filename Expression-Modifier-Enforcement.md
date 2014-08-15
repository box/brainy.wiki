Smarty does not escape strings by default. This means that--by default--web apps using Smarty are susceptible to XSS and other forms of client-side injection vulnerabilities. This is unacceptable from a security standpoint.

To solve this issue, the `Smarty::$enforce_expression_modifiers` member was introduced. This member expects an array of strings, where each string is the name of an acceptable modifier that each expression in the app must be processed with before being output.

For instance:

```smarty
My email address is {$email}.
```

If `Smarty::$enforce_expression_modifiers` is set to `['escape']`, the above template code will throw a `SmartyCompilerException`. To resolve the issue, the code must be written as the following:

```smarty
My email address is {$email|escape}.
```

Developers are encouraged to provide their own "safe" or "noescape" parameters that simply echo the string they are passed, to indicate that the string does not need to be escaped (perhaps it contains escaped HTML already). For example:

```php
<?php

/**
 * {|noescape} Modifier Function
 * @param string $string
 * @return string
 */
function smarty_modifier_noescape($string)
{
    return $string;
}
```

A more elaborate system will require an explanation of why the string is safe.


## Notes

- Enforced modifiers may have attributes. Attributes are not considered.
- Only the last modifier is considered. In the example above, `{$email|escape|capitalize}` would fail, as `escape` is not the last modifier in the modifier list.
- Modifiers apply to print expressions only. It does not enforce other uses, like `$bar` in this example: `{assign var="foo" value=$bar}`
- Enforcement is tested at compile time and does not affect runtime performance.
- Modifiers are not enforced within `{capture}`, as output is not generated. You will still need to apply a modifier to print the captured content.