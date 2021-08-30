# OptionGroup

``` swift
public struct OptionGroup: ContentNode, ValueableAttribute, LabelAttribute 
```

## Inheritance

[`ValueableAttribute`](./ValueableAttribute), [`LabelAttribute`](./LabelAttribute), [`ContentNode`](./ContentNode)

## Initializers

### `init(builder:)`

``` swift
public init(@HTMLBuilder builder: () -> HTML) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTML = "") 
```

## Properties

### `name`

``` swift
public var name: String 
```

### `attributes`

``` swift
public var attributes: [HTMLAttribute] = []
```

### `content`

``` swift
public var content: HTML
```
