### Request Variables

The PHP superglobals (`$_GET`, `$_POST`, etc.) are exposed on the `$smarty` template variable. This functionality will not be supported in future versions of Brainy. You should instead pass the information you need as variables.

This functionality is deprecated to encourage separation of application logic and presentation.


### Template Meta-Access

Access to the `$smarty.template_object` member is deprecated and will be eliminated in future versions of Brainy.

This functionality is deprecated to discourage magical behavior and eliminate application logic from presentation.


### Magic Delimiter String Access

The left and right [delimiter strings](Delimiter-Strings) are exposed by `$smarty.ldelim` and `$smarty.rdelim`. This feature will be removed in future versions of Brainy. Consider using [other means of escaping](Basic-Syntax#escaping) instead, or writing a purpose-built plugin.

This functionality is deprecated to eliminate confusion surrounding escaping template data.