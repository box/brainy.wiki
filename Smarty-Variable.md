The `$smarty` variable is a reserved variable in all templates. It stores information about the currently rendering template and the environment in which it is running.

## Members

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

### now

`$smarty.now` is a UNIX timestamp representing the current time. Accessing this member will call `time()` every time.

### section

`$smarty.section` contains information associated with the `{section}` block.

### template

`$smarty.template` contains the name of the current template.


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
