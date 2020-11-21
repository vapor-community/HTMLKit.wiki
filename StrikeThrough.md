# StrikeThrough

The <s> tag specifies text that is no longer correct, accurate or relevant.
The <s> tag should not be used to define replaced or deleted text, use the <del> tag to define replaced or deleted text.

``` swift
public struct StrikeThrough: ContentNode, LocalizableNode
```

## Inheritance

[`ContentNode`](./ContentNode), [`LocalizableNode`](./LocalizableNode)

## Initializers

### `init(_:)`

``` swift
public init(_ localizedKey: String)
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B: Encodable
```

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
