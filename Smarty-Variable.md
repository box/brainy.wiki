The `$smarty` variable is a reserved variable in all templates. It stores information about the currently rendering template and the environment in which it is running.

## Members

### block.child

`$smarty.block.child` contains the block content from the child template. This is used with the `force` argument on a `{block}` tag.

```smarty
{* child.tpl *}
{extends 'parent.tpl'}
{block 'text'}Content{/block}

{* parent.tpl *}
{block 'text' force=true}(({$smarty.block.child})){/block}
```

The above will produce the output `((Content))`.

### capture

`$smarty.capture` contains information associated with the `{capture}` block.

### foreach

`$smarty.foreach` contains information associated with named `{foreach}` blocks.

### now

`$smarty.now` is a UNIX timestamp representing the current time. Accessing this member will call `time()` every time.

### template

`$smarty.template` contains the name of the current template.

### version

`$smarty.version` contains the version of Brainy used to compile the template.

### ldelim

`$smarty.ldelim` contains the string used as the left [delimiter string](Delimiter-Strings).

This feature is currently [deprecated](Deprecated-Features#magic-delimiter-string-access).

### rdelim

`$smarty.rdelim` contains the string used as the right [delimiter string](Delimiter-Strings).

This feature is currently [deprecated](Deprecated-Features#magic-delimiter-string-access).
