The `{strip}` function will have new whitespace stripping rules in Brainy 2.0.


## Whitespace around angle brackets

Any whitespace followed by the `<` or preceded by `<` character will be removed:

```html
<div>
    foo
</div>

<div>foo</div>
```


## Whitespace between non-angle bracket characters is collapsed

```html
<table foo
  bar
  data-x="foo">

<table foo bar data-x="foo">
```