Config files are used to help move commonly used values out of templates and into a central place. This makes updating styles, text, or other data easy and simple, even for non-programmers.

Same config syntax:
```ini
# This is a comment

key = value
anotherKey = "anotherValue"

copyrightYear = 2014
backgroundColor = #fafafa

[CustomerSection]
customerName = "Fred"
customerType = "A good one"

[.HiddenSection]
secret = "shhhh"
longSecret = """This is a 
                very long secret."""

```

Comments are any line that starts with a `#` character.

Key-value pairs start with a string of alpha-numeric characters, an equals sign, and then a value. A value can be any string with optional quotes. Values that span multiple lines should use triple double-quotes (`"""`).

Key-value pairs can be placed into sections, which are lines surrounded by square brackets (`[]`).

Sections whose names start with a dot (`.`) are hidden and cannot be loaded into the template via `{config_load}`.


## Loading Config

Configuration can be loaded by using the [`{config_load}`](Functions#config_load) function. They can also be loaded using the `configLoad()` method in PHP.