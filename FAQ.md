## How is Brainy safer than Smarty?

For a start, Brainy cleans up many of the inconsistencies, bad practices, and antipatterns used in the Smarty codebase. For example, Smarty uses the `eval()` function in dozens of places. Brainy has removed those usages in all but a small handful of cases, and that number is decreasing.

Additionally, Brainy does the following:

- There are no sanctioned ways to execute arbitrary PHP in Brainy.
- Brainy adds and corrects many PHPDocs, meaning tools like [Augmented Types](https://github.com/box/augmented_types) can work more efficiently.
- Brainy adds features like [safe lookups](/box/brainy/wiki/Safe-Lookups), which can prevent and flag problems with templates.


## What about debugging?

Unlike Smarty, if a template is compiled and will be stored to the disk, Brainy will run the template after it has been written to disk rather than evaluating it with `eval()`. This means that JIT engines like HHVM warm up faster as well as providing useful stack traces when errors occur.

Brainy adds some whitespace to generated code, which can make it far simpler to debug issues with compiled templates.