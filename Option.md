# Option

``` swift
public struct Option: ContentNode, ValueableAttribute
```

## Inheritance

[`ValueableAttribute`](./ValueableAttribute), [`ContentNode`](./ContentNode)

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

## Methods

### `isSelected(_:)`

``` swift
public func isSelected(_ condition: Conditionable) -> Option
```
