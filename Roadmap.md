## Planned Releases

The following is a list of upcoming releases and the goals associated with each one. There is currently no timeline for release dates.


### 4.0.0

- At least 80% code coverage
- ~100% code coverage for included plugins
- Rewrite parser to create AST from template source rather than transliterating
- Performance optimizations
 - Dead code elimination optimizations
 - Constant folding optimizations
 - Merging `echo` statements to optimize output

Planned breaking changes:

- Removal of `SmartyBC` class


## Previous Major Releases

### 3.2.0

Fix for source file updates not resulting in updates to compiled templates.

### 3.1.0

Fix for crash on Windows when deleting files.

### 3.0.0

See the [Brainy 3.0 Changelog](Brainy-3.0-Changelog)

### 2.2.0

- `eval()` down to one usage

### 2.1.0

See the [Brainy 2.1 Changelog](Brainy-2.1-Changelog)

- `eval()` down to two usages

### 2.0.0

See the [Brainy 2.0 Changelog](Brainy-2.0-Changelog)

- Compiled `{capture}` (performance)
