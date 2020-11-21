# InsertedText

The <ins> tag defines a text that has been inserted into a document.
Tip:​ Also look at the <del> tag to markup deleted text.
Browsers will normally strike a line through deleted text and underline inserted text.

``` swift
public struct InsertedText: ContentNode
```

## Inheritance

[`ContentNode`](./ContentNode)

## Initializers

### `init(builder:)`

``` swift
public init(builder: () -> HTML)
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTML = "")
```

## Properties

### `name`

``` swift
var name: String
```

### `attributes`

``` swift
var attributes: [HTMLAttribute] = []
```

### `content`

``` swift
var content: HTML
```
