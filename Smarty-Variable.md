The `$smarty` variable is a reserved variable in all templates. It stores information about the currently rendering template and the environment in which it is running.

## Members

### block.child

`$smarty.block.child` contains the block text for the child template. See [template inheritance](Template-Inheritance) for more.

### block.parent

`$smarty.block.parent` contains the block text for the parent template. See [template inheritance](Template-Inheritance) for more.

### capture

`$smarty.capture` contains information associated with the `{capture}` block.

### config

`$smarty.config` is a mapping to the currently loaded configuration.

```smarty
{$smarty.config.bgcolor}
```

The above will output the value of `bgcolor` as defined by the currently loaded configuration.

### const

`$smarty.const` is a mapping to defined PHP constants.

```smarty
{$smarty.const.FOO}
```

The above template code will return the value of `FOO`.

### current_dir

`$smarty.current_dir` contains the directory containing the currently rendering template.

### now

`$smarty.now` is a UNIX timestamp representing the current time. Accessing this member will call `time()` every time.

### section

`$smarty.section` contains information associated with the `{section}` block.

### template

`$smarty.template` contains the name of the current template.

### version

`$smarty.version` contains the version of Brainy used to compile the template.


## Deprecated Members

### get

`$smarty.get` is a mapping to `$_GET`.

This feature is currently [deprecated](Deprecated-Features#request-variables).

### post

`$smarty.post` is a mapping to `$_POST`.

This feature is currently [deprecated](Deprecated-Features#request-variables).

### cookie

`$smarty.cookie` is a mapping to `$_COOKIE`.

This feature is currently [deprecated](Deprecated-Features#request-variables).

### server

`$smarty.server` is a mapping to `$_SERVER`.

This feature is currently [deprecated](Deprecated-Features#request-variables).

### env

`$smarty.env` is a mapping to `$_ENV`.

This feature is currently [deprecated](Deprecated-Features#request-variables).

### session

`$smarty.session` is a mapping to `$_SESSION`.

This feature is currently [deprecated](Deprecated-Features#request-variables).

### template_object

`$smarty.template_object` contains the currently rendering template object.

This feature is currently [deprecated](Deprecated-Features#template-meta-access).

### ldelim

`$smarty.ldelim` contains the string used as the left [delimiter string](Delimiter-Strings).

This feature is currently [deprecated](Deprecated-Features#magic-delimiter-string-access).

### rdelim

`$smarty.rdelim` contains the string used as the right [delimiter string](Delimiter-Strings).

This feature is currently [deprecated](Deprecated-Features#magic-delimiter-string-access).
