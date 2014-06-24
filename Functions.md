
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

{config_load}
{extends}
{for}
{foreach},{foreachelse}
@index
@iteration
@first
@last
@show
@total
{break}
{continue}
{function}
{if},{elseif},{else}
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