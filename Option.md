# Option

``` swift
public struct Option: ContentNode, ValueableAttribute 
```

## Inheritance

[`ValueableAttribute`](./ValueableAttribute), [`ContentNode`](./ContentNode)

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

## Methods

### `isSelected(_:)`

``` swift
public func isSelected(_ condition: Conditionable) -> Option 
```
