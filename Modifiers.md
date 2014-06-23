Modifiers are similar to functions, in that they accept a value and return a modified version of that value. Modifiers use a straightforward syntax:

```smarty
{$variable|modifier}
```

Modifiers can also take arguments, by separating arguments with colons:

```smarty
{$variable|modifier:1:"2"}
```

Note that modifiers have a higher precedence than binary operators, meaning they will only apply to the right-most component of an expression. For example:

```smarty
{4+5|cat:'1'}
```

The above will produce `55` rather than `91`. To avoid this behavior, use parentheses:

```smarty
{(4+5)|cat:'1'}
```

### Chaining

Modifiers can be chained as you might expect:

```smarty
{$variable|modifier:123:false|another_modifier:"foo"}
```

Modifiers are applied left-to-right.


## Built-In Modifiers

### capitalize

Capitalizes the first letter of each word in the string.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| boolean | no | `false` | Passing `true` will capitalize words with digits. |
| boolean | no | `false` | Passing `true` will capitalize words with capital letters. |

```smarty
{"foo bar a1 zAp"|capitalize} = Foo Bar a1 zAp
{"foo bar a1 zAp"|capitalize:true} = Foo Bar A1 zAp
{"foo bar a1 zAp"|capitalize:true:true} = Foo Bar A1 ZAp
```

### cat

Accepts a string and concatenates it with the first parameter.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `''` | The value is concatenated with the passed string. |

```smarty
{"foo"|cat} = foo
{"foo"|cat:"bar"} = foobar
```

### count_characters

Counts the number of characters in a value. This does not count whitespace by default.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| boolean | no | `false` | Passing `true` will count whitespace characters. |

```smarty
{"foo bar"|count_characters} = 6
{"foo bar"|count_characters:true} = 7
```

### count_paragraphs

Counts the number of paragraphs in a value. Paragraphs are spaced by two line breaks.

```smarty
{"foo\n\nbar"|count_paragraphs} = 2
```

### count_sentences

Counts the number of sentences in a value. Sentences are separated with punctuation and whitespace (essentially `/[\.\?!] /`).

```smarty
{"The quick brown fox jumps over the lazy dog. Hello!"|count_sentences} = 2
```


### count_words

Counts the number of words in a value. Words are delimited by whitespace.

```smarty
{"The quick brown fox jumps over the lazy dog. Hello!"|count_words} = 10
```


### date_format

Formats a date and time into the output of [`strftime()`](http://us2.php.net/strftime). Acceptable input includes UNIX timestamps, [`DateTime` objects](http://us2.php.net/class.DateTime), or any other value parseable by [`strtotime`](http://us1.php.net/strtotime).

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `'%b %e, %Y'` | The format for the date. |
| string | no | - | The format for the date if the input is empty. |

```smarty
{$smarty.now|date_format} = Jun 23, 2014
{$smarty.now|date_format:"%D"} = 06/23/2014
```

Note that for large websites, it may be desirable or necessary to provide your own date formatting modifier, since hard-coded date formats do not play well with internationalization.


### default

Returns the first parameter if the passed value is empty.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `''` | The default value to output. |

```smarty
{""|default:"foo"} = foo
{""|default} =
{"bar"|default:"foo"} = bar
```


### escape

Escape is used to escape values.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `'html'` | The escape format to use. Available: `html`, `htmlall`, `url`, `urlpathinfo`, `quotes`, `hex`, `hexentity`, `javascript`, `mail` |
| string | no | `'UTF-8'` | The character set to encode with. Any character set supported by [`htmlentities()`](http://us3.php.net/htmlentities) may be used. |
| boolean | no | `true` | When set to `false`, HTML entities will not be double-encoded. Only applies to `html` and `htmlall` formats. |

```smarty
{"'Stiff Opposition to Switching to PHP'"|escape}
&amp;#039;Stiff Opposition to Switching to PHP&amp;#039;

{"'Stiff Opposition to Switching to PHP'"|escape:'htmlall'} {* escapes ALL html entities *}
&amp;#039;Stiff Opposition to Switching to PHP&amp;#039;

<a href="?title={"'Stiff Opposition to Switching to PHP'"|escape:'url'}">
<a href="?title=%27Stiff%20Opposition%20to%20Switching%20to%20PHP%27">

{"'Stiff Opposition to Switching to PHP'"|escape:'quotes'}
\'Stiff Opposition to Switching to PHP\'

{'mail@example.com'|escape:'mail'}
mail [AT] example [DOT] com
```

`javascript`, `urlpathinfo`, `decentity`, `nonstd`, `hex`, and `hexentity` formats are [deprecated](Deprecated-Features#escape).

### from_charset

Transcodes a string from a given charset to the internal charset. This is the opposite of [`to_charset`](#to_charset).

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `'ISO-8859-1'` | The charset that the input is supposed to decode from. Any charset supported by [`mb_convert_encoding()`](http://us3.php.net/mb_convert_encoding) is acceptable. |


### indent

Indents a string on each line.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| int | no | `4` | The number of characters to indent by. |
| string | no | `' '` | The character used to indent. |


### lower

Returns the input in lowercase.

### nl2br

Converts line breaks to `<br />` tags. Equivalent to PHP's [`nl2br()`](http://us3.php.net/nl2br) function.

```smarty
{"foo\nbar"|nl2br} = foo<br />bar
```


### regex_replace

This modifier implements PHP's [`preg_replace()`](http://us1.php.net/preg_replace). This feature [is deprecated](Deprecated-Features#regex_replace-modifier) and should not be used.


### replace

This modifier implements PHP's [`str_replace()`](http://us3.php.net/str_replace). This feature [is deprecated](Deprecated-Features#replace-modifier) and should not be used.


### spacify

This modifier inserts a space between every character.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `' '` | The character to insert between each character. |

```smarty
{"foobar"|spacify} = f o o b a r
{"foobar"|spacify:"_"} = f_o_o_b_a_r
```


### string_format

Applies string formatting to the input based on a string format. This uses formats accepted by PHP's [`sprintf()`](http://us1.php.net/sprintf) function.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | yes | - | The format to use to format the string. |

```smarty
{123|string_format:"%d"} = 123
{123.456789|string_format:"%.2f"} = 123.45
```


### strip

Replaces all repeated spaces, line breaks, and tabs with a single space. This behaves the same as the `{strip}` block.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `' '` | The string to replace repeated whitespace with. |

```smarty
{"foo     bar"|strip} = foo bar
{"foo     bar"|strip:"&nbsp;"} = foo&nbsp;bar
```


### strip_tags

Strips any markup tags from the input. **You should NOT rely on this function to protect against XSS attacks.**

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| boolean | no | `true` | When set to `false`, tags are replaced by `''` instead of `' '`. |

```smarty
{"<b>Bold!</b><i>Italic!</i>"|strip_tags} =  Bold! Italic! 
{"<b>Bold!</b><i>Italic!</i>"|strip_tags:false} = Bold!Italic!
```


### to_charset

Transcodes the input from the internal charset to a given charset. This is the opposite of [`from_charset`](#from_charset).

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `'ISO-8859-1'` | The charset that the input is supposed to encode to. Any charset supported by [`mb_convert_encoding()`](http://us3.php.net/mb_convert_encoding) is acceptable. |


### truncate

Truncates a string to a character length.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| int | no | `80` | The length to truncate the input to. |
| string | no | `'...'` | A suffix to apply to the string when it exceeds the max length. |
| boolean | no | `false` | When `true`, the string will not be truncated at word boundaries. |
| boolean | no | `false` | When `true`, the string will be truncated at middle of the string, rather than at the end. |

```smarty
{"01234567890123456789012345678901234567890123456789012345678901234567890123456789 foo"|truncate}
01234567890123456789012345678901234567890123456789012345678901234567890123456789

{"foo bar"|truncate:5} = foo...
{"foo bar"|truncate:5:"!"} = foo!
{"foo bar"|truncate:5:"!":true} = foo b!
{"foo bar"|truncate:5:"...":true} = fo...ar
```


### unescape

Decodes `entity`, `html`, `htmlall`, and `url` escaped strings.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| string | no | `'html'` | The format to unescape from. Available: `html`, `htmlall`, `entity`, `url` |
| string | no | `'UTF-8'` | The character set to pass to the unescape function. Any charset supported by [`htmlentities()`](http://us2.php.net/htmlentities) is acceptable. |

```smarty
{"Foo &amp;amp; Bar"|unescape} = Foo &amp; Bar
{"hello%20world"|unescape:"url"} = hello world
```


### upper

Converts the input to uppercase.


### wordwrap

Wraps the input to a certain column width.

| Param Accepted | Required | Default | Purpose |
|---|---|---|---|
| int | no | `80` | The number of characters to wrap the input at. |
| string | no | `"\n"` | The string used to wrap the input. |
| boolean | no | `false` | When set to `true`, the input will be wrapped at characters rather than words. |
