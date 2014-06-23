### Request Variables

The PHP superglobals (`$_GET`, `$_POST`, etc.) are exposed on the `$smarty` template variable. This functionality will not be supported in future versions of Brainy. You should instead pass the information you need as variables.

This functionality is deprecated to encourage separation of application logic and presentation.


### Template Meta-Access

Access to the `$smarty.template_object` member is deprecated and will be eliminated in future versions of Brainy.

This functionality is deprecated to discourage magical behavior and eliminate application logic from presentation.