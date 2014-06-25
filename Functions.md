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
<?php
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

```smarty
{if $x == $y}
  {$x} equals {$y}
{else}
  {$x} does not equal {$y}
{/if}

{if $x is div by 3 && $x is div by 5}
  fizzbuzz
{elseif $x is div by 3}
  fizz
{elseif $x is div by 5}
  buzz
{else}
  {$x}
{/if}

```

### include

Includes another template in the current template.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| file | string | yes | - | Path of the file to include |
| assign | string | no | - | If specified, the contents of the template will be assigned to a variable with this name |
| cache_lifetime | int | no | - | Sets a cache lifetime of the template to this value |
| compile_id | string,int | no | - | Compiles the template with this compile ID |
| cache_id | string,int | no | - | Enable caching of the template using this cache ID |
| scope | string | no | `'local'` | Defines the scope which variables in the template should be declared to. `'parent'`, `'root'`, and `'global'` are acceptable. |
| [var ...] | mixed | no | - | Passes each additional attribute as a variable to the template |
| caching | - | - | - | When specified, caching will be enabled for the template |
| inline | - | - | - | When specified, the template will be compiled into the current template |

`cache_lifetime`, `compile_id`, and `cache_id` are [deprecated](Deprecated-Features#include-attributes).

```smarty
This is "first.tpl".
{include file="second.tpl"}
```

```smarty
This is "second.tpl".
```

When `first.tpl` is executed, it will output the following:

```
This is "first.tpl".
This is "second.tpl".
```

### ldelim

Outputs the left delimiter string.


### rdelim

Outputs the right delimiter string.


### literal

The contents of this block will not be parsed or compiled.

```smarty
{literal}
{* This will be output! *}
{$x} {$y}
{/literal}
```

The above code will output the following:

```
{* This will be output! *}
{$x} {$y}
```


### section and sectionelse

Used for looping over sequentially indexed arrays of data. You should prefer the `{foreach}` function instead.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | yes | - | Name of the section |
| loop | mixed | no | - | Data to iterate over |
| start | int | no | `0` | Index to begin looping at. Negative values will be subtracted from the input length. |
| step | int | no | `1` | The step value to iterate by |
| max | int | no | - | The maximum number of iterations that the loop will make |
| show | boolean | no | `true` | If set to `false`, the section will not be shown |

The `{section}` function [is deprecated](Deprecated-Features#section-functions).

Various properties are available on the section member (`$smarty.section.sectionName.propertyName`):

- `index`: The current, zero-based index of the array.
- `index_prev`: The previous, zero-based index of the array. On the first iteration, this is `-1`.
- `index_next`: The next, zero-based index of the array. On the first iteration, this is the value of `step`. Subsequent iterations will contain `index` incremented by `step`.
- `iteration`: The current, one-based index of the array.
- `first`: Boolean indicating whether this is the first iteration of the array.
- `last`: Boolean indicating whether this is the last iteration of the array.
- `rownum`: An alias to `iteration`.
- `loop`: The last index number iterated over. This can be used outside the `{section}` to determine how many items were iterated.
- `show`: Boolean value indicating whether the section will be displayed. This does NOT behave the same as `@show` from `{foreach}`, as it can be affected by the `show` property.
- `total`: The total number of iterations of the loop. This can be used outside the `{section}` to determine how many items were iterated.


```php
<?php
$smarty->assign('arrVar', [123, 456, 789]);
```

```smarty
{section name=firstSection loop=$arrVar}{$arrVar[firstSection]} {/section} = 123 456 789
{section name=secondSection loop=$arrVar max=2}{$arrVar[secondSection]} {/section} = 123 456
{section name=thirdSection loop=$arrVar stp=2}{$arrVar[thirdSection]} {/section} = 123 789

`sectionelse` syntax:
{section name=elseSection loop=$arrVar}
  {$smarty.section.customer.index}: {$arrVar[firstSection]}
{sectionelse}
  No iteration took place!
{/section}
```


### setfilter

Allows the application of a modifier (or chain of modifiers) or template filter against a block of content. `{setfilter}` functions can be nested, but only the innermost `{setfilter}` will apply to any given piece of text.

```smarty
{setfilter upper}
  This text will be made uppercase.
{/setfilter}

{setfilter upper}
  This text will be made uppercase.
  {setfilter lower}
    This text will be made lowercase, despite being inside `upper`.
  {/setfilter}
{/setfilter}
```

`{setfilter}` does not have an effect on included templates.

Template instance filter run in the following order:
- modifiers
- `default_modifier`
- `$escape_html`
- registered variable filters
- autoloaded variable filters
- template instance's variable filters

Everything after `default_modifier` can be disabled with the `nofilter` flag.


### strip

Removes whitespace from the template content. This is done at compile time, and consequently does not apply to variables used in the template.


### while

Loops until the provided condition is false. Uses the same comparison operators as `{if}` and `{elseif}`.

```smarty
{while $foo}
  $foo is still {$foo}
{/while}
```
