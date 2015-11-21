Template inheritance in Brainy 3 follows a set of fairly simple rules which are similar to other templating languages. Note that these semantics differ from those of Brainy 2 and Smarty.

A template may inherit from another template if the first instruction in the template (excluding `{* set strict *}`) is `{extends}`:

```smarty
{extends file="foo"}
```

Unlike Brainy 2 and Smarty 3, the value of `file` on the `{extends}` tag can be any expression, not just static values.

After an `{extends}` tag, the following tags are valid:

- `{strip}`
- Whitespace
- `{block}`
- Comments

Non-whitespace text or other tags will raise a compiler exception. `{block}`s may contain any form of content that a normal template could use. `{strip}` may only contain the items listed above.

By default, the contents of each block override the contents of blocks with the same name in templates that are extended. So for instance:

```smarty
{* child.tpl *}
{extend file='parent.tpl'}
{block name='foo'}child{/block}

{* parent.tpl *}
{block name='foo'}parent{/block}
```

The above will output `child`, because the `{block}` in `child.tpl` will override the `{block}` in `parent.tpl`.


## Reverse Inheritance

Inherited functions can include their descendants' content inside themselves using `$smarty.block.child`. To do this, add the `force` attribute to the block.


```smarty
{* child.tpl *}
{extend file='parent.tpl'}
{block name='foo'}child{/block}

{* parent.tpl *}
{block name='foo' force}parent {$smarty.block.child} parent{/block}
```

The above will output `parent child parent`.


## Terminal vs. Non-terminal Blocks

A `{block}` is terminal when it is in a location that does not extend another template. This includes:

- `{block}`s in templates that do not have an `{extend}`
- `{block}`s inside other blocks

A terminal block will do one of the following:

- If the `force` attribute is present or no other block has been defined with its name, the block's contents will be printed.
- The contents of the block from an inheriting template will be output
