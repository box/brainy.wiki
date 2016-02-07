## How is Brainy safer than Smarty?

For a start, Brainy cleans up many of the inconsistencies, bad practices, and antipatterns used in the Smarty codebase. For example, Smarty uses the `eval()` function in dozens of places. Brainy has removed those usages in all but one case (where templates are executed without being saved to disk).

Additionally, Brainy does the following:

- All critical security features are enabled by default, rather than being opt-in.
- There are no ways to execute arbitrary PHP in Brainy.
- Environment variables cannot be accessed from templates in Brainy.
- Brainy adds and corrects many PHPDocs, meaning tools like [Augmented Types](https://github.com/box/augmented_types) can work more efficiently.
- Brainy adds features like [safe lookups](/box/brainy/wiki/Safe-Lookups), which can prevent and flag problems with templates.
- Brainy removes many undocumented or deprecated Smarty features, or dangerous footguns (like many of the encodings on `|escape`).
- Brainy uses Composer as an autoloader and does not rely on arbitrarily `require()`ing files. This can prevent certain types of attacks.


## How is Brainy faster?

Brainy includes many optimizations. In the compiler, hot code has been hand-optimized for performance. Unnecessary abstractions have been removed outright. Optimizations to the language grammar have led to faster parse times.

Compiled template code is designed to minimize memory allocation in the PHP runtime and take better advantage of output buffers and their performance characteristics. Brainy removes dynamism in the template runtime, leading to better JITted code in HHVM and PHP 7. Additionally, basic template optimizations can be performed, reducing the number of operations performed at runtime.