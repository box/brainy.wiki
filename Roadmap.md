## Planned Releases

The following is a list of upcoming releases and the goals associated with each one. There is currently no timeline for release dates.

### 2.2.0

- `eval()` down to one usage

### 3.0.0

See the [Brainy 3.0 Changelog](Brainy-3.0-Changelog)

- Full namespacing
- Most formatting issues resolved; linting rules expanded
- Performance optimizations
  - Better runtime performance
  - Faster initial compilation times
  - Less I/O during recompilation
  - Less memory used during template rendering
- Testing improvements, vastly improved code coverage

Planned breaking changes:

- Removal of template config system
- Removal of filters
- Removal of default handlers

### 3.1.0

- At least 80% code coverage
- 100% code coverage for included plugins

Planned breaking changes:

- Removal of deprecated plugins from core codebase


## Past Releases

### 2.0.0

See the [Brainy 2.0 Changelog](Brainy-2.0-Changelog)

- Compiled `{capture}` (performance)

### 2.1.0

See the [Brainy 2.1 Changelog](Brainy-2.1-Changelog)

- `eval()` down to two usages