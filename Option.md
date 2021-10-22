# Option

The `<option>`element

``` swift
public struct Option: ContentNode, DisabledAttribute, LabelAttribute, ValueAttribute 
```

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`LabelAttribute`](./LabelAttribute), [`ValueAttribute`](./ValueAttribute), [`ContentNode`](./ContentNode)

## Initializers

### `init(builder:)`

``` swift
public init(@HTMLBuilder builder: () -> HTMLContent) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTMLContent = "") 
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
public var content: HTMLContent
```

## Methods

### `isSelected(_:)`

``` swift
public func isSelected(_ condition: Conditionable) -> Option 
```
