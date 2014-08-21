Smarty has many features which may introduce risk. These risks may come from different sources:

- External side effects
- Data sources that bypass security features
- Deprecated Smarty syntax or features
- Ambiguous or hard-to-understand Smarty syntax

Strict mode removes this risk by making usages of deprecated features throw compiler exceptions.


## Using

To enable strict mode, you can do any of the following:

1. Set `Smarty::$strict_mode` to `true`. This enables strict mode universally.
2. Add `{* strict mode *}` to the top of each template. This enables strict mode only on the templates on which it appears. It does not apply to included templates. The strict mode comment MUST appear before any other template construct, even `{extends}`.

The first approach is good for new projects. The latter approach is more appropriate for existing projects that are being refactored.

## Features of Strict Mode

### Banned Syntax

- `XOR` operator
- `|@modifier`
- `reset()`, `current()`, `end()`, `prev()`, and `next()`
- `isset()` performed on config variables
- Variable method calls
  - `$foo->$bar`
  - `$foo->{$bar}`
  - ...
- Variable variables
  - `$$foo`
  - `${bar}`
- `{section}` tags
- Dot syntax with expressions: `$foo.{$x+1}`
- Dot syntax with variable indices: `$foo.$bar`
- Numbers in hex format
- `instanceof`, `is not div by`, `is not even`, `is even by`, `is not even by`, `is not odd`, `is odd by`, and `is not odd by`
- Resource/stream access by `$zlib:y`
- Block object tags
- Assignments with attributes without using `{assign}`: `{$x=$y scope="global"}`


### Banned Plugins

- `append`
- `textformat`
- `html_*`
- `mailto`
- `math`
- `debug_print_var`
- `from_charset` and `to_charset` (templates should not be aware of encoding)
- `noprint`
- `section`
- `unescape`


### Banned Special Variables

- `$smarty.cookies`
- `$smarty.section`
- `$smarty.get`, `$smarty.post`, `$smarty.request`, `$smarty.env`, `$smarty.server`, `$smarty.session`
- `$smarty.template_object`
- `$smarty.const`