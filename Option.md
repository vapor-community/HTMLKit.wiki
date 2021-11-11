# Option

The `<option>`element

``` swift
public struct Option: ContentNode, DisabledAttribute, LabelAttribute, ValueAttribute 
```

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`LabelAttribute`](./LabelAttribute), [`ValueAttribute`](./ValueAttribute), [`ContentNode`](./ContentNode)

## Initializers

### `init(content:)`

``` swift
public init(content: () -> String) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: String = "") 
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
public var content: String
```
