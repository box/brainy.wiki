Custom functions in Brainy 3 are very different than in previous iterations of Brainy and Smarty. Rather than discuss the differences, this page will describe the new behavior.


## Scoping

When a function is defined, it creates its own local scope.

```smarty
{$var = 'hi'}
{function name=foo}
  {$var = 'hello'}
{/function}
{call name=foo}
{$var} {* "hi" *}
```

Parameters and their values do not escape the function.

```smarty
{$test = 'empty'}
{function name=foo test='param'}{/function}
{call name=foo}
{$test} {* "empty" *}
```

Functions are lexically bound to the template that they are defined in.

```smarty
{* In include.tpl: *}
{$test = 'hello'}
{function name=foo test='param'}
  {$test}
{/function}


{* In main.tpl: *}
{include file='include.tpl'}
{$test = 'whatever'}
{call name=foo} {* "hello" *}
```


## Declaration

Functions are declared at runtime rather than at compile time.

```smarty
{call name=foo} {* Will throw an exception because foo has not been declared yet *}
{function name=foo}{/function}
```

## Plugin Shorthand

In Smarty 3, it was made possible to call a function using the following shorthand:

```smarty
{function name=foo}
  {$bar}
{/function}

{foo bar='hello world'} {* "hello world" *}
```

Previous versions of Brainy and versions of Smarty had complicated semantics around how this worked. In Brainy 3, unknown functions compile to their equivalent `{call}` variant:

```smarty
{function name=foo}
  {$bar}
{/function}

{call name=foo bar='hello world'} {* "hello world" *}
```

## Parameters

Default parameter values are evaluated at call time rather than declaration time.

```smarty
{function name=foo param=output(1)}
  {output(2)}
{/function}
{output(3)}
{call name=foo}
{call name=foo}
```

The above will call `output()` with:

- 3
- 1
- 2
- 1
- 2