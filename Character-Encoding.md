**NOTE!** As of Brainy 2.1, UTF-8 is the only character encoding that is officially supported by Brainy.


## Legacy Documentation

Multiple encoding formats exist. Brainy will use UTF-8 by default in almost all cases. Make sure the [multibyte string package](http://us1.php.net/mbstring) is installed to take full advantage of the benefits of Unicode in your application. If the package is not available, PHP's default encoding of ISO-8859-1 (Latin1) is used.

You can change the default encoding using the `SMARTY_RESOURCE_CHAR_SET` constant. Any valid, supported encoding name is acceptable.

```php
<?php
// Use Japanese character encoding
if (function_exists('mb_internal_charset')) {
   mb_internal_charset('EUC-JP');
}
define('SMARTY_RESOURCE_CHAR_SET', 'EUC-JP');
```