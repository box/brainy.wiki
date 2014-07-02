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


## Custom Resources

Custom resources can be implemented by adding a plugin named `resource.resource_name.php` in the plugins directory where `resource_name` is the name of your resource. For example:

```php
<?php

/**
* MySQL Resource
*
* Resource Implementation based on the Custom API to use
* MySQL as the storage resource for Smarty's templates and configs.
*
* Table definition:
* <pre>CREATE TABLE IF NOT EXISTS `templates` (
*   `name` varchar(100) NOT NULL,
*   `modified` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
*   `source` text,
*   PRIMARY KEY (`name`)
* ) ENGINE=InnoDB DEFAULT CHARSET=utf8;</pre>
*
* Demo data:
* <pre>INSERT INTO `templates` (`name`, `modified`, `source`) VALUES ('test.tpl', "2010-12-25 22:00:00", '{$x="hello world"}{$x}');</pre>
*
* @package Resource-examples
* @author Rodney Rehm
*/
class Smarty_Resource_Mysql extends Smarty_Resource_Custom {
 // PDO instance
 protected $db;
 // prepared fetch() statement
 protected $fetch;
 // prepared fetchTimestamp() statement
 protected $mtime;

 public function __construct() {
     try {
         $this->db = new PDO("mysql:dbname=test;host=127.0.0.1", "smarty", "smarty");
     } catch (PDOException $e) {
         throw new SmartyException('Mysql Resource failed: ' . $e->getMessage());
     }
     $this->fetch = $this->db->prepare('SELECT modified, source FROM templates WHERE name = :name');
     $this->mtime = $this->db->prepare('SELECT modified FROM templates WHERE name = :name');
 }
 
 /**
  * Fetch a template and its modification time from database
  *
  * @param string $name template name
  * @param string $source template source
  * @param integer $mtime template modification timestamp (epoch)
  * @return void
  */
 protected function fetch($name, &$source, &$mtime)
 {
     $this->fetch->execute(array('name' => $name));
     $row = $this->fetch->fetch();
     $this->fetch->closeCursor();
     if ($row) {
         $source = $row['source'];
         $mtime = strtotime($row['modified']);
     } else {
         $source = null;
         $mtime = null;
     }
 }
 
 /**
  * Fetch a template's modification time from database
  *
  * @note implementing this method is optional. Only implement it if modification times can be accessed faster than loading the comple template source.
  * @param string $name template name
  * @return integer timestamp (epoch) the template was modified
  */
 protected function fetchTimestamp($name) {
     $this->mtime->execute(array('name' => $name));
     $mtime = $this->mtime->fetchColumn();
     $this->mtime->closeCursor();
     return strtotime($mtime);
 }
}
```

This can then be used as you would expect:

```smarty
This is a template.
{include file="mysql:foo/bar.tpl"}
```