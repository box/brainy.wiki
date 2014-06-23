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