### Request Variables

The PHP superglobals (`$_GET`, `$_POST`, etc.) are exposed on the `$smarty` template variable. This functionality will not be supported in future versions of Brainy. You should instead pass the information you need as variables.

This functionality is deprecated to encourage separation of application logic and presentation.


### compiler_class

This feature is deprecated because there is no formal definition for an acceptable value. Further, the supporting code is liable to break between dot releases.


### use_include_path

This feature is deprecated because it can cause incompatibility issues between environments and generally causes confusion. It is a source of problems.


### assignByRef

The `assignByRef` method is deprecated, as its usefulness is extremely limited in PHP5. In cases where `assignByRef` *is* useful, its use discourages proper separation of presentation from application logic.


### Template Meta-Access

Access to the `$smarty.template_object` member is deprecated and will be eliminated in future versions of Brainy.

This functionality is deprecated to discourage magical behavior and eliminate application logic from presentation.


### Magic Delimiter String Access

The left and right [delimiter strings](Delimiter-Strings) are exposed by `$smarty.ldelim` and `$smarty.rdelim`. This feature will be removed in future versions of Brainy. Consider using [other means of escaping](Basic-Syntax#escaping) instead, or writing a purpose-built plugin.

This functionality is deprecated to eliminate confusion surrounding escaping template data.


### Escape

Some formats supported by the `escape` modifier are deprecated.

- `htmlall` is considered unsafe and will be removed in [Brainy 2.0](Brainy-2.0-Changelog).
- `hex` and `hexentity`: This functionality is deprecated due to its inability to deal with certain Unicode characters in a reliable way.
- `urlpathinfo`: This functionality is deprecated because it exhibits strange and potentially unexpected behavior. The implementation is undocumented and does not account for all types of URLs.
- `decentity`: This functionality is deprecated because it is undocumented, redundant, and based on another deprecated format (`hexentity`).
- `nonstd`: The original purpose of this format is unclear and adds no tangible value to the project.
- `javascript`: This format does not safely escape JavaScript and lulls the programmer into a false sense of security.


### regex_replace Modifier

The `regex_replace` modifier is deprecated because it discourages the separation of application logic and presentation.


### replace Modifier

The `replace` modifier is deprecated because it discourages the separation of application logic and presentation.


### append Function

The `{append}` function appends an item to an array in a template. This feature is deprecated because it discourages separation of application logic and presentation.


### `{if}` and `{elseif}` Operators

`is even by`, `is not even by`, `is odd by`, and `is not odd by` are deprecated for the following reasons:

- Deceptive and confusing naming
- Infrequently used
- Confusing logic prevents readable code
- Multiple ways to return the same value
- Introduces some application logic into presentation
- We could not for the life of us come up with a way to use this reasonably. #literallycanteven


### include Attributes

The `cache_lifetime`, `compile_id`, and `cache_id` attributes of the `{include}` function are deprecated. Templates should have no knowledge of their own caching state in Brainy.


### section Functions

The `{section}` function is deprecated, as it is made redundant by `{for}`, `{foreach}` and `{while}`.


## Deprecated HTML Functions

The following functions are deprecated and should not be used:

- `html_select_date`
- `html_select_time`
- `html_table`

These functions provide little value over manually building their respective data structures. Further, they make their associated code significantly harder to debug and maintain, and obfuscate the original design intention.

The behavior of these functions is complex and poorly defined. Use them at your own risk. They are included in Brainy for compatibility purposes only.

Some additional functions have had their attributes deprecated:


### html_checkboxes Attributes

The `escape`, `values`, `output`, and `assign` options are deprecated.

- `escape`: This attribute is deprecated, since disabling it opens potential security vulnerabilities. Write custom checkbox code instead.
- `values` and `output` are deprecated in favor of `options`. Use `options` instead.
- `assign` is deprecated as its behavior is redundant. Use a `{capture}` function instead.

Additionally, the `extra` and `strict` attributes are deprecated.


### html_options Attributes

The `values` and `output` options are deprecated. They are deprecated in favor of `options`. Use `options` instead.

Additionally, the `extra` and `strict` attributes are deprecated.

The ability to nest arrays to create `<optgroup>` elements is deprecated, as it is a poorly defined feature. Generate `<optgroup>` elements manually instead.


### html_radios Attributes

The `escape`, `values`, `output`, and `assign` options are deprecated.

- `escape`: This attribute is deprecated, since disabling it opens potential security vulnerabilities. Write custom checkbox code instead.
- `values` and `output` are deprecated in favor of `options`. Use `options` instead.
- `assign` is deprecated as its behavior is redundant. Use a `{capture}` function instead.

Additionally, the `extra` and `strict` attributes are deprecated.


## Deprecated Helper Functions

### mailto

This function is deprecated because it can generate inline JavaScript, which can cause potential problems or even introduce the possibility of a security vulnerability. Additionally, the protection scheme that it uses is ineffective against modern spam spiders.


### math

This function is deprecated because it includes potentially unsafe `eval()`-based logic and **will be removed** in future versions of Brainy.

Use the built-in support for binary operators in Brainy instead.
