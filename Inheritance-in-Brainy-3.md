Template inheritance in Brainy 3 follows a set of fairly simple rules which are similar to other templating languages. Note that these semantics differ from those of Brainy 2 and Smarty.

A template may inherit from another template if the first instruction in the template (excluding `{* set strict *}`) is `{extends}`:

```smarty
{extends file="foo"}
```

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


## `$smarty.block.child`

Inherited functions can include their descendants' content inside themselves using `$smarty.block.child`. To do this, add the `force` attribute to the block.


```smarty
{* child.tpl *}
{extend file='parent.tpl'}
{block name='foo'}child{/block}

{* parent.tpl *}
{block name='foo' force}parent {$smarty.block.child} parent{/block}
```

The above will output `parent child parent`.