A resource is a location that templates and config files can be retrieved from. By default, Brainy uses the filesystem to retrieve files, though it may be more appropriate in some cases to use other sources of data.

## Built-In Resources

### Files

```php
<?php
$brainy->display('template.tpl'); // File resources are the default
$brainy->display('file:template.tpl');
```

Files are the default resource type. When a file resource is requested, it is searched for in the following locations:

- **Templates:** `Smarty::$template_dir`
- **Config:** `Smarty::$config_dir`

The PHP `include_path` is NOT considered by default, though you can enable the (deprecated) `Smarty::$use_include_path` member to turn this behavior on.

Both relative and absolute paths can be used in a file path. The currently security policy may disallow access to certain directories, though.

Absolute Windows file paths must begin with a drive letter.


### String Resources

A string resource is similar to the concept of a data URI. The contents of the object to be retrieved is passed as the resource name. For example:

```php
<?php
$brainy->display('string:The template will output this text!');
```

String resources are compiled and cached as you would expect, meaning there is a low performance overhead for using this technique.


### Eval Resources

An eval resource is very similar to a string resource, however it is not cached. In Brainy, eval resources behave almost identically to string resources.

```php
<?php
$brainy->display('eval:The template will output this text!');
```


### Stream Resources

Stream resources enable the use of PHP streams as resources. If a stream is available with the provided resource name, it will be used if no other resource is available with that name.

```php
<?php
// Create a demo stream
stream_wrapper_register("global", "ResourceStream");
$fp = fopen("global://test_stream_name", "r+");
fwrite($fp, 'hello world!');
fclose($fp);

$brainy->display('global:test_stream_name'); // Outputs "hello world!"
```


### Extends Resources

Sometimes, resources may require inheritance that cannot normally be provided without a model similar to file resources. In this case, extends resources can fill this gap.

```php
<?php
$brainy->display('extends:parent.tpl|child.tpl|grandchild.tpl');
```

In the above example, `child.tpl` will be loaded, with `parent.tpl` as the parent and `grandchild.tpl` as the child of `child.tpl`.

Each of the resources listed in an extends resource can be their own resources:

```php
<?php
$brainy->display('extends:string:Parent Template|eval:Child Template|file:grandchild.tpl');
```

Note that eval resources' property of not saving compiled templates is overridden by the extends resource.

Extends resources should NOT be used unless it is not possible to perform template inheritance at the template level.