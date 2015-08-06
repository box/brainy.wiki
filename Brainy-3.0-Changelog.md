## Breaking Changes

- The `template_dir`, `config_dir`, `compile_dir`, and `plugins_dir` methods have been removed. You should use the appropriate getters and setters instead.
- The various `getTags` methods were removed after never having been fully supported.


### Namespacing

Brainy has been namespaced under the `\Box\Brainy` namespace. You should prefer this to using `require` or `include`.

#### Renamed Classes

<dl>

<dt>Smarty_Internal_Utility</dt>
<dd>\Box\Brainy\Compiler\BatchUtil</dd>

<dt>Smarty_Internal_Data</dt>
<dd>\Box\Brainy\Templates\TemplateData</dd>

</dl>


### Removal of the config system

Template config has grown wild and is largely unused and unmaintained. The system has been removed.


## Planned Changes

- Removal of autoload filters. Filters must be explicitly loaded.
- Ban the use of superglobals in templates (`allow_super_globals`)