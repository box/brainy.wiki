## Members

The following is a list of class variables available on the `Smarty` class.

| Member | Type | Purpose |
|----|----|----|----|
| public $auto_literal = true | boolean | When `true`, [delimiter strings](Delimiter-Strings) will be ignored if they are surrounded by whitespace. |
| public $autoload_filters = [] | array | A map of filter types (`string`) to arrays of filter names (`string[]`) to be loaded on every Brainy invocation |
| private $cache_dir = './cache' | string | The name of the directory where templates are cached. You should access this via `getCacheDir` and `setCacheDir`. This path must be writeable. |
| public $cache_id = null | string, null | A unique cache identifier. Setting this to a unique value allows multiple cached versions of the same template. |
| public $cache_lifetime = 3600 | int | The amount of time that a cached template will live for. `$caching` must be turned on for this to have an effect. `-1` will prevent the cache from expiring. `0` will disable the cache. |
| public $cache_locking = false | boolean | When `true`, cached templates will not be generated concurrently by multiple requests. |
| public $caching = false | int, boolean | Controls the caching strategy. `Smarty::CACHING_LIFETIME_CURRENT` and `Smarty::CACHING_LIFETIME_SAVED` enable caching. `Smarty::CACHING_LIFETIME_CURRENT` uses `$cache_lifetime` to determine if the cache has expired. `Smarty::CACHING_LIFETIME_SAVED` works similarly, except `$cache_lifetime` is checked at the time the cache is generated. If `$compile_check` is `true`, cached content will be regenerated when the templates or configs change. If `$force_compile` is `true`, caching will be disabled. |
| public $caching_type = 'file' | string | Specifies the name of the caching handler to use. |
| public $compile_check = true | boolean, int | When `true` or `Smarty::COMPILECHECK_ON`, templates and config are checked for changes. If changes exist, the template will be recompiled regardless of whether it has been compiled or cached. Disabling this in production may yield performance improvements if templates and config do not change. If set to `Smarty::COMPILECHECK_CACHEMISS`, compiled templates are revalidated once a cache file is generated, preventing multiple `compile_check`s when a cached template expires. |
| private $compile_dir = './templates_c' | string | The name of a the directory where compiled template are stored. You should access this via `getCompileDir` and `setCompileDir`. This path must be writeable. |
| public $compile_id = null | string, null | A unique identifier for compiled templates. Setting this to a unique value allows multiple compiled versions of the same template. |
| public $compile_locking = true | boolean | When `true`, concurrent template compilation is disabled. |
| public $compiler_class | string | This feature is [deprecated](Deprecated-Features#compiler_class) and should not be used. |
| public $config_booleanize = true | boolean | When `true`, config values of on/true/yes and off/false/no get converted to boolean values automatically rather than returning their string value. |
| public $config_dir = './configs' | string | The name of a the directory where config files are found. You should access this via `getConfigDir`, `setConfigDir`, and `addConfigDir`. |
| public $config_overwrite = true | boolean | When `true`, repeated values in config files will overwrite previous config values with the same name. |
| public $config_read_hidden = false | boolean | When `true`, hidden sections in config (sections whose names begin with `.`) will not be hidden. |
| public $default_config_type = 'file' | string | The resource type to use for config files. |
| public $default_modifiers = [] | string[] | An array of modifier names. Each modifier in this member will be applied to every variable used in all templates. For instance, `['escape:"htmlall"']` will HTML-escape all variables by default. Variables may use the `{$variable nofilter}` syntax to prevent this behavior. |
| public $default_resource_type = 'file' | string | The type of resource to use to load templates. |
| public $default_config_handler_func = null | string, null | Expects the name of a function to use to fetch config when it cannot be fetched through the default means. The function should use the prototype `(string $resource_type, string $resource_name, string &$config_content, int &$modified_timestamp, Smarty $smarty)`. It is expected to return a string (a path to a file) or `false` if no default config could be loaded. |
| public $default_template_handler_func = null | string, null | Expects the name of a function to use to fetch templates when it cannot be fetched through the default means. The function should use the prototype `(string $resource_type, string $resource_name, string &$config_content, int &$modified_timestamp, Smarty $smarty)`. It is expected to return a string (a path to a file) or `false` if no default config could be loaded. |
| public $direct_access_security = true | boolean | When `true`, browsers will be blocked from accessing compiled or cached templates. Changing this to `false` is not recommended. |
| public $error_reporting = null | mixed | When not `null`, the value of this member is used for PHP's `error_reporting` level when rendering templates. Consider using the `muteExpectedErrors()` method instead. |
| public $escape_html = false | boolean | When `true`, all variables will be wrapped in `htmlspecialchars({$variable}, ENT_QUOTES, SMARTY_RESOURCE_CHAR_SET)` implicitly. Variables may use the `{$variable nofilter}` syntax to prevent this behavior. |
| public $force_cache = false | boolean | When `true`, Brainy will never use the cached versions of templates, though cache files will continue to be generated if `$caching` specifies it. Do not use this in production. |
| public $force_compile = false | boolean | When `true`, Brainy will never use the compiled versions of templates, though compiled files will continue to be generated. This overrides `$compile_check`. Do not use this in production. |
| public $left_delimiter = '{' | string | The left [delimiter string](Delimiter-Strings). |
| public $locking_timeout = 10 | int | The maximum amount of time that a cached template will lock for, when `$cache_locking` is set. |
| public $merge_compiled_includes = false | boolean | When `true`, included templates will be compiled into the templates that they are included in. The [`{include}`](Functions#include) function has an attribute that allows this to be performed on a case-by-case basis. |
| private $plugins_dir = './plugins' | string | The name of a the directory where plugin files are found. You should access this via `getPluginDir`, `setPluginDir`, and `addPluginDir`. |
| public $right_delimiter = '}' | string | The right [delimiter string](Delimiter-Strings). |
| private $template_dir = './templates' | string | The name of a the directory where plugin files are found. You should access this via `getTemplateDir`, `setTemplateDir`, and `addTemplateDir`. |
| public $use_include_path = false | boolean | When `true`, the `include_path` will be respected for finding file resources. This feature is [deprecated](Deprecated-Features#use_include_path) and should not be used. |
| public $use_sub_dirs = false | boolean | When `true`, subdirectories will be created within the cache and compile directories. This is useful for applications with very large numbers of templates, as it minimizes the number of files in each of the directories. This does not work when PHP's `safe_mode` is set to `on`. |


## Methods

| Method | Returns | Purpose |
|----|----|----|----|
| public addConfigDir(string\|array $dir, string $key) | - | Adds `$dir` to the list of directories that config files are searched for. `$key` provides an array key. |
| public addPluginsDir(string\|array $dir) | - | Adds `$dir` to the list of directories that plugins are searched for. |
| public addTemplateDir(string\|array $dir, string $key) | - | Adds `$dir` to the list of directories where templates are searched for. `$key` provides an array key. |
| public append(mixed $var)<br>public append(string $varname, mixed $var, bool $merge=false) | - | Appends an element to an assigned array. If only an array is passed, it is expected to be an associative array mapping the name of the array to the value to append to it. If `$merge` is `true`, the array is merged instead of appended. |
| public appendByRef(string $varname, mixed $var, bool $merge=false) | - | Performs the same action as `append`, but by reference. |
| public assign(mixed $var)<br>public assign(string $varname, mixed $var) | - | Assigns `$var` to the variable in `$varname`. If an associative array is passed as the only parameter, it is a mapping of variables to assign to the values to assign to them. |
| public assignByRef(string $varname, mixed $var) | - | Performs the same action as `assign` but by reference. This feature is [deprecated](Deprecated-Features#assignbyref). |
| public clearAllAssign() | - | Clears the values assigned to all variables. |
| public clearAllCache(int $expire_time=0) | - | Clears all items from the template cache. If `$expire_time` is set, only files older than `$expire_time` seconds will be deleted. `Smarty::CLEAR_EXPIRED` can also be passed to delete all expired templates. |
| public clearAssign(string|string[] $var) | - | If `$var` is a string, the variable with that name will be cleared. If `$var` is an array of strings, each of the variable names listed within it will be cleared. |
| public clearCache(string $template, string $cache_id=null, string $compile_id=null, int $expire_time=0) | - | Clears the cache of the template `$template`. If `$cache_id` or `$compile_id` are specified, they will limit the operation to only cached files with those IDs, respectively. If `$expire_time` is set, it will be used as the minimum age for files to be deleted. `Smarty::CLEAR_EXPIRED` can also be passed to delete all expired templates. |
| public clearCompiledTemplate(string $template, string $compile_id, int $expire_time=0) | - | Clears a compiled template with name `$template`. If `$compile_id` is specified, it will limit the operation to only cached files with that compile ID. If `$expire_time` is set, it will be used as the minimum age for files to be deleted. `Smarty::CLEAR_EXPIRED` can also be passed to delete all expired templates. |
| public clearConfig(string $var=null) | - | Clears all assigned config variables. If `$var` is specified, only the config variable with that name will be cleared. |
| public  | - |  |
| public  | - |  |
| public  | - |  |
| public  | - |  |