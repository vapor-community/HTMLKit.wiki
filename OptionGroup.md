# OptionGroup

``` swift
public struct OptionGroup: ContentNode, ValueableAttribute, LabelAttribute
```

## Inheritance

[`ValueableAttribute`](./ValueableAttribute), [`LabelAttribute`](./LabelAttribute), [`ContentNode`](./ContentNode)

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
