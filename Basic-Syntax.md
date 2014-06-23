## Comments

Comments are arbitrary strings surrounded by asterisks and the delimiter strings. By default, these look like the following:

```smarty
{* This is a comment! *}
```

Comments will not be rendered when the template is fetched. If you would like the comment to be persisted into the final HTML of the page, consider using HTML comments instead:

```smarty
{* This will not be sent to the browser. *}
<!-- This WILL be sent to the browser. -->
```

## Variables

Like PHP, variables start with a dollar sign. The characters that can be used in a variable name are essentially the same as [variable names available in PHP](http://us3.php.net/language.variables).

Variables must be surrounded by the delimiter strings. By default, they look like this:

```smarty
Hello, my name is {$name}!
```

### Members

Members in PHP are accessed using the arrow operator (`->`). In Brainy, they can be accessed in this way, or using a C-style dot operator.

```smarty
Their name is {$person.name}.<br>
Their age is {$person->age}.
```

Both syntaxes are equivalent.


### Subscripts, Array Lookups

Subscripts, like in PHP, use square brackets.

```smarty
The second person's age is {$people[1].age}.
```

Subscripts can contain expressions, as well.

```smarty
The person next to the current person is {$people[$current+1].name}
```

### Config Variables

Configuration variables can be accessed using the exposed `$smarty.config` variable, or by surrounding the variable with hashes (`#`). The hash syntax is [deprecated in Brainy](Deprecated-Syntax).

```smarty
The config value "foo" is {$smarty.config.foo}.<br>
The config value "bar" is {#bar#}.
```

## Template Functions

Template functions are written as their own tag. The syntax is equivalent to the following:

```smarty
{function_name foo="bar" abc="def"}
```

Some functions are built-in to Brainy. Others are made available as plugins.

Template functions are not to be confused with [modifiers](#Modifiers) or functions passed to the template environment.


### Attributes

Attributes are the means by which arguments are passed to template functions. Attributes are structured in the form `attribute_name=value` where `attribute_name` is the name of the attribute and `value` is an expression.

```smarty
{assign var="person_name" val=$person.name}
```

Some attributes do not require a value, such as the `inline` attribute on the `{include}` template function:

```smarty
{include file="included.tpl" inline}
```

## Double Quotes

Double quotes behave similarly to their PHP counterparts. Variables can be used inside of double quotes as you would expect:

```smarty
{assign var="message" val="Hello, $person_name! Welcome!"}
```

Smarty-style [backticks](http://www.smarty.net/docs/en/language.syntax.quotes.tpl) are not supported. Smarty 3-style nested tags are currently supported, but [are deprecated](Deprecated-Syntax). This syntax is similar to the PHP curly-brace syntax, though the configured delimiter strings will be used instead of curly braces. Additionally, the contents of the string may be any valid expression.

```smarty
{assign var="message" val="Hello, {$person->name}! Welcome!"}
```

## Binary Operators

All numeric binary operators from PHP are supported within expressions. Bitwise binary operators are not supported.

```smarty
{$left} time {$right} equals {$left*$right}
```

It is recommended that binary operators be used sparingly.


## Escaping

Sometimes it is necessary to use the delimiter characters in a template. For instance, you may need to surround a piece of JavaScript with curly braces. In this case, the curly braces may need to be escaped.

### Literal Blocks

The first and simplest means of escaping is to use the `{literal}` block:

```smarty
{assign var="foo" value="Hello!"}
{literal}
  {$foo}
{/literal}
```

The above will output `{$foo}`.


### Delim Template Functions

The `{ldelim}` and `{rdelim}` template functions will output the left and right delimiter strings.

```smarty
<script>
function greet() {ldelim}
    alert('Hello!');
{rdelim}
</script>
```

If the left and right delimiters are curly braces, the output of the above will be valid JavaScript.


### Auto-Literal

Delimiter strings surrounded on all sides by whitespace will be output:

```smarty
<script>
function greet() {
    alert('Hello!');
}
</script>
```

Because the curly braces in the above code are surrounded on their left and right by spaces and line breaks, they do not get compiled as any sort of template construct.

