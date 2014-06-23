Data can easily be passed into a Brainy template. Simply use the `assign()` method on the `Smarty` object:

```php
<?php
$smarty->assign('variable', 'value');
```

This data is then available in the template using the standard variable lookup syntax:

```smarty
{$variable}
```

Note that all variables observe the normal [scoping rules](Scoping).