By default, the delimiter strings for a template are `{` and `}`. This means that templates look like this:

```smarty
{* This is a comment *}
Hello {$person.name}!
```

It may be necessary to change the delimiter characters. For example, you might want to use syntax that renders properly in HTML:

```php
$smarty->left_delimiter = '<!--{';
$smarty->right_delimiter = '}-->';
```

Now, the same template from above would look like this:

```smarty
<!--{* This is a comment *}-->
Hello <!--{$person.name}-->!
```

Note that you should never mix and match delimiters. All of your templates should use the same delimiter syntax, or your compiled templates may produce unexpected and undefined output.