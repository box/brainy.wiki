### counter

Used to print a count every time it is invoked.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | no | `'default'` | Name of the counter |
| start | int | no | 1 | The first number to count from |
| skip | int | no | 1 | The interval to count by (similar to "step") |
| direction | string | no | `'up'` | The direction to count. `'up'` and `'down'` are acceptable values. `down` is equivalent to multiplying `skip` by `-1`. |
| print | boolean | no | `true` | Whether to print the value. If `false`, the count is returned, so the function can be used in expressions. Sets to `false` if `assign` is non-empty. |
| assign | string | no | - | When assigned, the current count will be assigned to the variable named by this attribute |

```smarty
{counter} = 1
{counter} = 2
{counter} = 3
{counter} = 4

{counter name="second" start=4 skip=2} = 4
{counter name="second"} = 6
{counter name="second"} = 8
{counter name="second"} = 10

{counter name="third" direction="down" start=10} = 10
{counter name="third"} = 9
{counter name="third"} = 8

{counter name="fourth" assign="foo"}
{counter name="fourth"}
{counter name="fourth"}
{assign var="foo" value={counter name="fourth"}}
{$foo} = 3

```

### cycle

Alternates a set of values

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | no | `'default'` | Name of the counter |
| values | mixed | yes | - | Comma-delimited string of values or array of values to cycle through |
| print | boolean | no | `true` | Whether to print the value. If `false`, the value is returned, so the function can be used in expressions. Sets to `false` if `assign` is non-empty. |
| advance | boolean | no | `true` | Whether or not to advance to the next value |
| delimiter | string | no | `','` | The delimiter to use to break up `values`, if it is a string |
| assign | string | no | - | When assigned, the current value will be assigned to the variable named by this attribute |
| reset | boolean | no | `false` | When set, the cycle will return to its original value |

```smarty
{for $i=0 to 3}{cycle values="even,odd"} {/for} = even odd even

{for $i=0 to 10}
  {capture name="output"}
    {cycle values=",,fizz" name="fizzer"}
    {cycle values=",,,,buzz" name="buzzer"}
  {/capture}
  {if $output}{$output}{else}{$i}{/if}
{/for} = 1 2 fizz 4 buzz fizz 7 8 fizz

```


### html_checkboxes

Outputs a HTML checkbox group using the provided data.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | no | `'checkbox'` | Name of the checkbox list |
| values | array | yes | - | Array of values for the checkboxes. Not required if `options` is set. |
| output | array | yes | - | Array of labels for the checkboxes. Not required if `options` is set. |
| selected | mixed | no | `''` | The selected value (`string` or object with `_toString` method) or an array of selected values |
| options | array | yes | - | An associative array of labels and values, where the keys are the values. Not required if `values` and `output` are used. |
| separator | string | no | `''` | The separator to delimit checkboxes with |
| assign | string | no | `''` | When set, the markup for the checkboxes will be assigned to the variable named in this attribute |
| labels | boolean | no | `true` | When `true`, `<label>` tags are added to the output |
| label_ids | boolean | no | `false` | When `true`, `id=""` attributes are added to the `<label>` and `<input>` tags. |
| escape | boolean | no | `true` | Escapes the labels and content when set to `true` |

The `escape`, `values`, `output`, and `assign` options are [deprecated](Deprecated-Features#html_checkboxes-attributes).

```php
<?php
$smarty->assign(
    'checkboxes',
    [
        'first'=>'First!',
        'second'=>'Second',
        'last'=>'Last!',
    ]
);
```

```smarty
{html_checkboxes name="checks" options=$checkboxes selected="second"}

{* The above produces the below. *}
<label><input type="checkbox" name="checks[]" value="first" />First!</label><br />
<label><input type="checkbox" name="checks[]" value="second" checked="checked" />Second</label>
<label><input type="checkbox" name="checks[]" value="last" />Last</label><br />

```


### html_image

Outputs an HTML image tag.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| file | string | yes | - | Path to the image |
| height | string | no | - | The height of the image. Calculated automatically if the file can be found. |
| width | string | no | - | The width of the image. Calculated automatically if the file can be found. |
| basedir | string | no | Doc root of the server | Directory to base relative paths on |
| alt | string | no | `''` | Alt text for the image |
| href | string | no | - | URL to link the image to |
| path_prefix | string | no | - | Prefix for the output path. This is useful for specifying, for example, a CDN hostname. |

```smarty
{html_image file="200_300_hero.png"}
<img src="200_300_hero.png" alt="" width="200" height="300" />

{html_image file="/relative/path/200_300_hero.png"}
<img src="/relative/path/200_300_hero.png" alt="" width="200" height="300" />
```


### html_options

Outputs a HTML checkbox group using the provided data.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | no | `''` | Name of the `<select>` element |
| values | array | yes | - | Array of values for the options. Not required if `options` is set. |
| output | array | yes | - | Array of labels for the options. Not required if `options` is set. |
| selected | mixed | no | `''` | The selected value (`string` or object with `_toString` method) or an array of selected values |
| options | array | yes | - | An associative array of labels and values, where the keys are the values. Not required if `values` and `output` are used. |

The `strict`, `values`, and `output` attributes, as well as the ability to nest arrays to create `<optgroup>`s are [deprecated](Deprecated-Features#html_options-attributes).

```php
<?php
$smarty->assign(
    'options',
    [
        'first'=>'First!',
        'second'=>'Second',
        'last'=>'Last!',
    ]
);
```

```smarty
{html_options name="sel" options=$options selected="second"}

{* The above produces the below. *}
<select name="sel">
<option name="first">First!</option>
<option name="second" selected="selected">Second</option>
<option name="last">Last!</option>
</select>

```


### html_radios

Outputs a HTML radio group using the provided data.

| Name | Param Accepted | Required | Default | Purpose |
|---|---|---|---|---|
| name | string | no | `'radio'` | Name of the radio list |
| values | array | yes | - | Array of values for the radios. Not required if `options` is set. |
| output | array | yes | - | Array of labels for the radios. Not required if `options` is set. |
| selected | mixed | no | `''` | The selected value (`string` or object with `_toString` method) or an array of selected values |
| options | array | yes | - | An associative array of labels and values, where the keys are the values. Not required if `values` and `output` are used. |
| separator | string | no | `''` | The separator to delimit radios with |
| assign | string | no | `''` | When set, the markup for the radios will be assigned to the variable named in this attribute |
| labels | boolean | no | `true` | When `true`, `<label>` tags are added to the output |
| label_ids | boolean | no | `false` | When `true`, `id=""` attributes are added to the `<label>` and `<input>` tags. |
| escape | boolean | no | `true` | Escapes the labels and content when set to `true` |

The `escape`, `values`, `output`, and `assign` options are [deprecated](Deprecated-Features#html_radios-attributes).

```php
<?php
$smarty->assign(
    'radios',
    [
        'first'=>'First!',
        'second'=>'Second',
        'last'=>'Last!',
    ]
);
```

```smarty
{html_radios name="rad" options=$radios selected="second"}

{* The above produces the below. *}
<label><input type="radio" name="rad" value="first" />First!</label><br />
<label><input type="radio" name="rad" value="second" checked="checked" />Second</label>
<label><input type="radio" name="rad" value="last" />Last</label><br />

```


### html_select_date
### html_select_time
### html_table
### mailto
### math
### textformat