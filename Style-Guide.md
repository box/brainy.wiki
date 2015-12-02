The following is a guide for formatting templates.

## Basics

- Always save templates as UTF-8.
- Templates should use Unix LF (linefeed) line ending.
- Templates should end with a single Unix LF (linefeed) character.
- If [strict mode](Strict-Mode) is not enabled globally, templates should always begin with `{* set strict *}`.
- Because templates are almost always rendered and returned to a browser, tabs should be used instead of spaces to minimize payload.
- Templates should be wrapped in `{strip}` tags if possible.
- If a template is wrapped in a `{strip}` tag, omit the closing `{/strip}`. `{strip}` tags do not need to be closed at the end of a template.
- File names should use `kebab-case`
- The preferred file extension for templates is `.tpl`


## Best Practices

- Avoid using `{capture}`. Prefer `{assign}`, `{store}` and `{load}`, and `{include}`.
- Only use `{function}` within a single template. Do not use a `{function}` defined in one template from another template.
- Prefer `{call}` to the implicit function syntax. `{call name='foo'}` vs `{foo}`
- Prefer to pass variables with `{include}` rather than relying on parent scope.
- Do not indent code within a `{strip}` tag.


## Expressions

All expressions should follow the [PSR-2 coding style guide for PHP](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md). An expression is any code inside curly braces. Additionally:

- Variables should use `camelCase`
- A single space should be used on either side of binary operators. `{1 + 2 * 3 / 4 > 5 && $foo}`
- Strings should use single quotes. Strings containing single quotes should use double quotes.


## Functions

Brainy's "tags" should be formatted as follows.

- NEVER use shorthand. I.e., `{include file='foo'}` should be preferred to `{include 'foo'}`
- Always include a single space after the function name.
- A single space should be between each argument. `{include file='foo' variable='bar' another='argument'}`
- If more than three arguments are provided to a function, separate each argument with a line break, indenting each line once.

```
{func_name
    foo='bar'
    zip='zap'
    abc='def'
```

- When creating functions, function names should always use `snake_case`.


## Modifiers

- Modifiers should accept no more than two additional arguments. If a modifier needs more arguments, it should be converted to a function.
- When creating modifiers, modifier names should always use `snake_case`.