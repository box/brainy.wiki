## What is Brainy?

Brainy is a fork and partial rewrite of Smarty, a template engine for PHP. Smarty allows programmers to write code that separates application logic from the presentation of the application. As a matter of hygiene, this is a best practice. Brainy helps to increase the safety of that separation while providing conveniences to help avoid tedious or repetitive code.

Brainy makes it easy to write safe code. By passing all HTML through Brainy, it becomes easy to ensure best practices are used, while avoiding code that could cause potential bugs. Additionally, Brainy encourages the programmer to keep application logic out of the presentation, eliminating many potential pitfalls of PHP development.

Brainy's features include the following:

- Use of modern, fast PHP code
- Support for many programming conveniences
- Highly extensible plugin architecture
- Experimental support for HHVM compatibility


## Installation

### Pre-requirements

Brainy requires an environment running the following:

- PHP 5.3 or higher, or HHVM 3.1.0 or higher


### Basic Installation

1. Compose Brainy into your project. To do this, add `box/brainy` to [your `composer.json` dependencies](https://getcomposer.org/doc/01-basic-usage.md#the-require-key) and run `composer install`.
2. Require the `Smarty.class.php` file from the `/vendor/box/brainy/src/Brainy/` directory.

   ```php
   require('vendor/box/brainy/src/Brainy/Smarty.class.php');
   ```
   Note that support for comprehensive auto-loading and PHP namespaces is coming!

3. Use Brainy just like you'd use Smarty!
   
   ```php
   $smarty = new Smarty();
   ```

It is not recommended to update your `include_path` to include the Brainy source directory.


### Doing More

Once Brainy is in place, it should be usable by default. However, it may be necessary to update where Brainy pulls templates, puts compiled templates, and performs other actions. Each directory can be configured using the corresponding Smarty class property listed below.

| Default Directory | Purpose | Property | Setter |
|---|---|---|---|
| templates/ | Where templates are pulled from | `$smarty->template_dir` | `$smarty->setTemplateDir()` |
| templates_c/ | Where compiled templates are stored | `$smarty->compile_dir` | `$smarty->setCompileDir()` |
| configs/ | Where configuration is stored | `$smarty->config_dir` | `$smarty->setConfigDir()` |
| cache/ | Where cached files are stored | `$smarty->cache_dir` | `$smarty->setCacheDir()` |

Be sure to check whether you need to update the default directories. Also verify that your application has the correct permissions to access those directories.

Permissions can be checked with the `testInstall()` method on the `Smarty` class.

#### Permissions

It is recommended that you `chown` the `templates_c/` and `cache/` directories to `nobody:nobody` and set the access rights for both directories to `770`.