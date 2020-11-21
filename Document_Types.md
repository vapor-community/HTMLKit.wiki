# Document.Types

``` swift
public enum Types
```

## Inheritance

`String`

## Enumeration Cases

### `html5`

``` swift
case html5
```

### `html4Strict`

This DTD contains all HTML elements and attributes, but does NOT INCLUDE presentational or deprecated elements (like font). Framesets are not allowed.

``` swift
case html4Strict
```

### `html4Transitional`

This DTD contains all HTML elements and attributes, INCLUDING presentational and deprecated elements (like font). Framesets are not allowed.

``` swift
case html4Transitional
```

### `html4Frameset`

This DTD is equal to HTML 4.01 Transitional, but allows the use of frameset content.

``` swift
case html4Frameset
```

### `xhtmlStrict`

This DTD contains all HTML elements and attributes, but does NOT INCLUDE presentational or deprecated elements (like font). Framesets are not allowed. The markup must also be written as well-formed XML.

``` swift
case xhtmlStrict
```

### `xhtmlTransitional`

This DTD contains all HTML elements and attributes, INCLUDING presentational and deprecated elements (like font). Framesets are not allowed. The markup must also be written as well-formed XML.

``` swift
case xhtmlTransitional
```

### `xhtmlFrameset`

This DTD is equal to XHTML 1.0 Transitional, but allows the use of frameset content.

``` swift
case xhtmlFrameset
```

### `xhtml`

This DTD is equal to XHTML 1.0 Strict, but allows you to add modules (for example to provide Ruby support for East-Asian languages).

``` swift
case xhtml
```
