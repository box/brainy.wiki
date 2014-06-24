### append

Creating or appends arrays during the executing of the template.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| var | string | yes | - | Name of the variable to assign to |
| value | string | yes | - | The value to assign |
| index | string | no | `'last'` | The location to place the new element. `'first'` and `'last'` are acceptable |
| scope | string | no | `'local'` | The scope that the variable should be placed in. `'local'`, `'parent'`, `'root'`, and `'global'` are acceptable. |

This feature [is deprecated](Deprecated-Features#append-Function).


### assign

Assigns a value to a template variable.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| var | string | yes | - | Name of the variable to assign to |
| value | string | yes | - | The value to assign |
| scope | string | no | `'local'` | The scope that the variable should be placed in. `'local'`, `'parent'`, `'root'`, and `'global'` are acceptable. |

```smarty
{assign var="name" value="Matt"}
{$name} = Matt
```


### block

Block facilitates template inheritance. A `{block}` is a named portion of a template. When a child template specifies a block with the same name as a block in a parent template, the block in the parent template will be overridden.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | yes | - | Name of the block |


Parameters for `{block}`s in child templates:

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | yes | - | Name of the block |
| append | no value | no | - | If set, the contents of the block will append the block in the parent rather than overriding it. |
| prepend | no value | no | - | If set, the contents of the block will prepend the block in the parent rather than overriding it. |
| hide | no value | no | - | If set, the contents of the block will be thrown out if no ancestor templates specify a block with the same name. |


```smarty
Parent Template
{block name="content"}Original Value{/block}
```

```smarty
{extends file="parent.tpl"}
Child Template
{block name="content"}New Value{/block}
```

If the parent template is rendered, it will produce the following output:

```
Parent Template
Original Value
```

If the child template is rendered, it will produce the following output:

```
Parent Template
New Value
```


### break

Breaks the current loop. This works for [`{for}`](#for), [`{foreach}`](#foreach), [`{while}`](#while), and [`{section}`](#section).


### call

Calls a template function, as defined by the [{function}](#function) function.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | yes | - | Name of the variable to template function to call |
| assign | string | no | - | The name of the variable to store the output in |
| [var ...] | mixed | no | - | Arguments to pass to the template function |


```smarty
{function name=testfunc var1="default"}
  test {$var1}
{/function}

{call name=testfunc} {* Will output "test default" *}

{call name=testfunc assign="output"}
{$output} = test default

{call name=testfunc var1="hello!"} {* Will output "test hello!" *}

{call name=testfunc assign="output" var1="how's it going?"}
{$output} = test how's it going?
```


### capture

Captures the output of its contents and stores the output in a variable.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | no | `'default'` | Name of the captured block |
| assign | string | no | - | Name of the variable to assign captured output to |
| append | string | no | - | Name of an array variable to append captured output to |


```smarty
{capture name="first"}
Hello!
{/capture}

{$smarty.capture.first} = Hello!

{capture assign="output"}
This is the second block.
{/capture}

{$output} = This is the second block.

{capture append="arrayVar"}first{/capture}
{capture append="arrayVar"}second{/capture}
{capture append="arrayVar"}third{/capture}
{foreach $arrayvar as $text}{$text} {/foreach} = first second third

```


### config_load

Loads configuration (accessible via `$smarty.config`, or `#varName#`) from a configuration file into the template.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| file | string | yes | - | Path to the config file |
| section | string | no | - | Name of the section of the file to load |
| scope | string | no | `'local'` | Scope to load the variables into. Normal [scoping rules](Scoping) are observed. |

Example config file, stored in `config/styles.conf`:
```
# Default Styles

fontFamily = "sans-serif"
color = "#222"

[terribleClient]
fontFamily = "Comic Sans"
color = "#b00"
```

```smarty
{config_load file="styles.conf"}

<style>
body {
    font-family: {$smarty.config.fontFamily}; /* sans-serif */
    color: {$smarty.config.color}; /* #222 */
}
</style>
```

The following template demonstrates how you would use sections:

```smarty
Terrible Client's Template
{config_load file="styles.conf" section="terribleClient"}

<style>
body {
    font-family: {$smarty.config.fontFamily}; /* Comic Sans */
    color: {$smarty.config.color}; /* #b00 */
}
</style>
```


#### continue

Continues to the next iteration of the current loop. This works for [`{for}`](#for), [`{foreach}`](#foreach), [`{while}`](#while), and [`{section}`](#section).


### extends

Used in child templates with template inheritance to denote which template to use as the parent.

- The `{extends}` function must be on the first line of the template.
- Any content other than [`{block}`](#block) functions are ignored.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| file | string | yes | - | Path to the parent template file |

```smarty
{extends file="parent.tpl"}

{block name="header"}
This is the header.
{/block}
```


### for and forelse

```smarty
Basic syntax:
{for $i=0 to 10}{$i} {/for} = 0 1 2 3 4 5 6 7 8 9
{for $i=$start to $end}{$i} {/for}

Stepped syntax:
{for $i=0 to 10 step 2}{$i} {/for} = 0 2 4 6 8

`forelse` syntax:
{for $i=10 to 0}
  {$i}
{forelse}
  No iteration took place!
{/for}
```

The contents of the iterator variable (the variable to the left of the `=`) will be overwritten on each iteration of the loop. It will not be cleared after the loop has completed (i.e.: the scope is not limited to the body of the loop).

`{forelse}` will be invoked if the start value is greater than or equal to the end value, or if the values of `max` and/or the step prevent the body of the loop from ever running.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| max | int | no | - | Sets the maximum number of iterations |

```smarty
{for $i=0 to 10 max=5}{$i} {/for} = 0 1 2 3 4
```

The [`{break}`](#break) and [`{continue}`](#continue) functions are allowed within `{for}` function blocks.


### foreach and foreachelse

Used to loop over PHP arrays of data.

```php
$smarty->assign('arrayVar', ['first', 'second', 'third']);
$smarty->assign('mapVar', [
    'first'=>'hello',
    'second'=>'world',
    'third'=>'!',
]);
$smarty->assign('emptyArr', []);
```

```smarty
{foreach $arrayVar as $value}{$value} {/foreach} = first second third

{foreach $mapVar as $key=>$value}
 {$key} and {$value}
{/foreach}
{*
first hello
second world
third !
*}

{foreach $emptyArr as $value}
  {$value}
{foreachelse}
  Nothing to iterate!
{/foreach}
```

The [`{break}`](#break) and [`{continue}`](#continue) functions are allowed within `{foreach}` function blocks.

The `{foreach}` function also supports properties on the value variable, which are listed below:

- `@key`: Exposes the key of the current element. This is the same as if you used the `$key=>$value` syntax.
- `@index`: The current, zero-based array index.
- `@iteration`: The current, one-based array index.
- `@first`: Boolean containing whether the current iteration is the first.
- `@last`: Boolean containing whether the current iteration is the last.
- `@show`: Boolean available after a `{foreach}` block to determine whether data has been displayed or not.
- `@total`: Integer containing the total number of elements in the iterated array.

```smarty
{foreach $mapVar as $key=>$value}
 {* $key and $value@key are equivalent *}
 {$key} == {$value@key}
{/foreach}

{foreach $arrayVar as $value}
 {$value@iteration}.) {$value}
{/foreach}
{*
1.) first
2.) second
3.) third
*}

{foreach $emptyArr as $value}{/foreach}

{if $value@show}Something showed!{/if}

```


### function

Creates a template function that can be called by [`{call}`](#call).

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | yes | - | Name of the template function |
| [var ...] | mixed | no | - | Default values of arguments passed to the function |

Default values for arguments must be literal primitives (strings, integers, booleans, etc.) and may not contain dynamic content (variable references, objects, etc.).

See [`{call}`](#call) for examples.


### if, elseif, and else

`{if}`, `{elseif}`, and `{else}` functions allow 


| Operator | Alternates | PHP Equivalent |
|---|---|---|
| == | eq | `==` |
| != | neq, ne | `!=` |
| > | gt | `>` |
| < | lt | `<` |
| >= | gte, ge | `>=` |
| <= | lte, le | `<=` |
| === |  | `===` |
| ! | not | `!` |
| % | mod | `%` |
| is div by |  | `$left % $right == 0` |
| is even |  | `$left % 2 == 0` |
| is even by |  | `$left % $right == 0` |
| is odd |  | `$left % 2 == 1` |
| is odd by |  | `$left % $right != 0` |
| is not div by |  | `$left % $right != 0` |
| is not even |  | `$left % 2 == 1` |
| is not even by |  | `$left % $right != 0` |
| is not odd |  | `$left % 2 == 0` |
| is not odd by |  | `$left % $right == 0` |

`is even by`, `is not even by`, `is odd by`, and `is not odd by` are [deprecated](Deprecated-Features).

{include}
{insert}
{ldelim},{rdelim}
{literal}
{section},{sectionelse}
.index
.index_prev
.index_next
.iteration
.first
.last
.rownum
.loop
.show
.total
{setfilter}
{strip}
{while}