Variables in Brainy are scoped according to the template that they are declared in. Variables assigned manually to the `Smarty` object are given a "global" scope.

Each template sees the variables declared within itself and all variables declared in each template in the chain of templates leading back to PHP.

```php
<?php
// This will assign the string 'bar' to the variable 'foo'.
// It will be available in all templates.
$smarty->assign('foo', 'bar');
```

### Data Objects

Data objects can be created that--when passed to the `display()` method--will override values in the global `Smarty` object scope. For example:

```php
<?php
$smarty->assign('myVar', 'original');

$data = $smarty->createData();
$data->assign('myVar', 'new');

$smarty->display('template.tpl', $data);
```

`template.tpl` will see the value `'new'` instead of `'original'`.


### Template Objects

Template objects can also be used to expose variables:

```php
<?php
$smarty->assign('myVar', 'original');

// $tpl will NOT see myVar.
$tpl = $smarty->createTemplate('template.tpl');
$tpl->display();

// $tpl2 WILL see myVar.
$tpl2 = $smarty->createTemplate('template.tpl', $smarty);
$tpl2->display();

// $tpl3 WILL see myVar, but it will contain 'new'.
$tpl3 = $smarty->createTemplate('template.tpl', $smarty);
$tpl3->assign('myVar', 'new');
$tpl3->display();
```
