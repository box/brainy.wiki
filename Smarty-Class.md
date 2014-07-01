## Members

The following is a list of class variables available on the `Smarty` class.

| Member | Visibility | Expected Type | Default | Purpose |
|----|----|----|----|----|
| auto_literal | public | boolean | `true` | When `true`, [delimiter strings](Delimiter-Strings) will be ignored if they are surrounded by whitespace. |
| autoload_filters | public | array | `[]` | A map of filter types (`string`) to arrays of filter names (`string[]`) to be loaded on every Brainy invocation |
| cache_dir | private | string | `'./cache'` | The name of the directory where templates are cached. You should access this via `getCacheDir` and `setCacheDir`. This path must be writeable. |
| cache_id | public | string, null | `null` | A unique cache identifier. Setting this to a unique value allows multiple cached versions of the same template. |
| cache_lifetime | public | int | `3600` | The amount of time that a cached template will live for. `$caching` must be turned on for this to have an effect. `-1` will prevent the cache from expiring. `0` will disable the cache. |
| cache_locking | public | boolean | `false` | When `true`, cached templates will not be generated concurrently by multiple requests. |
| caching | public | int, boolean | `false` | Controls the caching strategy. `Smarty::CACHING_LIFETIME_CURRENT` and `Smarty::CACHING_LIFETIME_SAVED` enable caching. `Smarty::CACHING_LIFETIME_CURRENT` uses `$cache_lifetime` to determine if the cache has expired. `Smarty::CACHING_LIFETIME_SAVED` works similarly, except `$cache_lifetime` is checked at the time the cache is generated. If `$compile_check` is `true`, cached content will be regenerated when the templates or configs change. If `$force_compile` is `true`, caching will be disabled. |
| caching_type | public | string | `'file'` | Specifies the name of the caching handler to use. |
| compile_check | public | boolean, int | `true` | When `true` or `Smarty::COMPILECHECK_ON`, templates and config are checked for changes. If changes exist, the template will be recompiled regardless of whether it has been compiled or cached. Disabling this in production may yield performance improvements if templates and config do not change. If set to `Smarty::COMPILECHECK_CACHEMISS`, compiled templates are revalidated once a cache file is generated, preventing multiple `compile_check`s when a cached template expires. |
| compile_dir | private | string | `'./templates_c'` | The name of a the directory where compiled template are stored. You should access this via `getCompileDir` and `setCompileDir`. This path must be writeable. |
| compile_id | public | string, null | `null` | A unique identifier for compiled templates. Setting this to a unique value allows multiple compiled versions of the same template. |
| compile_locking | public | boolean | `true` | When `true`, concurrent template compilation is disabled. |
| compiler_class | public | string | `'Smarty_Internal_SmartyTemplateCompiler'` | The name of the class used to compile templates. It is not recommended that you change this value. |
| config_booleanize | public | boolean | `true` | When `true`, config values of on/true/yes and off/false/no get converted to boolean values automatically rather than returning their string value. |
| config_dir | public | string | `'./configs'` | The name of a the directory where config files are found. You should access this via `getConfigDir`, `setConfigDir`, and `addConfigDir`. |
| config_overwrite | public | boolean | `true` | When `true`, repeated values in config files will overwrite previous config values with the same name. |
| config_read_hidden | public | boolean | `false` | When `true`, hidden sections in config (sections whose names begin with `.`) will not be hidden. |
| default_config_type | public | string | `'file'` | The resource type to use for config files. |
| default_modifiers | public | string[] | `[]` | An array of modifier names. Each modifier in this member will be applied to every variable used in all templates. For instance, `['escape:"htmlall"']` will HTML-escape all variables by default. Variables may use the `{$variable nofilter}` syntax to prevent this behavior. |
| default_resource_type | public | string | `'file'` | The type of resource to use to load templates. |
| default_config_handler_func | public | string, null | `null` | Expects the name of a function to use to fetch config when it cannot be fetched through the default means. The function should use the prototype `(string $resource_type, string $resource_name, string &$config_content, int &$modified_timestamp, Smarty $smarty)`. It is expected to return a string (a path to a file) or `false` if no default config could be loaded. |
| default_template_handler_func | public | string, null | `null` | Expects the name of a function to use to fetch templates when it cannot be fetched through the default means. The function should use the prototype `(string $resource_type, string $resource_name, string &$config_content, int &$modified_timestamp, Smarty $smarty)`. It is expected to return a string (a path to a file) or `false` if no default config could be loaded. |
| direct_access_security | public | boolean | `true` | When `true`, browsers will be blocked from accessing compiled or cached templates. Changing this to `false` is not recommended. |
| error_reporting | public | mixed | `null` | When not `null`, the value of this member is used for PHP's `error_reporting` level when rendering templates. Consider using the `muteExpectedErrors()` method instead. |
| escape_html | public | boolean | `false` | When `true`, all variables will be wrapped in `htmlspecialchars({$variable}, ENT_QUOTES, SMARTY_RESOURCE_CHAR_SET)` implicitly. Variables may use the `{$variable nofilter}` syntax to prevent this behavior. |
| force_cache | public | boolean | `false` | When `true`, Brainy will never use the cached versions of templates, though cache files will continue to be generated if `$caching` specifies it. Do not use this in production. |
| force_compile | public | boolean | `false` | When `true`, Brainy will never use the compiled versions of templates, though compiled files will continue to be generated. This overrides `$compile_check`. Do not use this in production. |
| left_delimiter | public | string | `{` | The left [delimiter string](Delimiter-Strings). |
| locking_timeout | public | int | `10` | The maximum amount of time that a cached template will lock for, when `$cache_locking` is set. |
| merge_compiled_includes | public | boolean | `false` | When `true`, included templates will be compiled into the templates that they are included in. The [`{include}`](Functions#include) function has an attribute that allows this to be performed on a case-by-case basis. |
| plugins_dir | private | string | `'./plugins'` | The name of a the directory where plugin files are found. You should access this via `getPluginDir`, `setPluginDir`, and `addPluginDir`. |
| right_delimiter | public | string | `}` | The right [delimiter string](Delimiter-Strings). |
| template_dir | private | string | `'./templates'` | The name of a the directory where plugin files are found. You should access this via `getTemplateDir`, `setTemplateDir`, and `addTemplateDir`. |
| use_include_path | public | boolean | `false` | When `true`, the `include_path` will be respected for finding file resources. This feature is [deprecated](Deprecated-Features#use_include_path) and should not be used. |
| autoload_filters | public | array | `[]` | A map of  |
| autoload_filters | public | array | `[]` | A map of  |
| autoload_filters | public | array | `[]` | A map of  |


## Methods