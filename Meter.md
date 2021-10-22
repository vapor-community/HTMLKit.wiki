# Meter

The `<meter>`element

``` swift
public struct Meter: ContentNode, ValueAttribute, MinimumValueAttribute, MaximumValueAttribute, HighAttribute, OptimumAttribute 
```

## Inheritance

[`HighAttribute`](./HighAttribute), [`MaximumValueAttribute`](./MaximumValueAttribute), [`MinimumValueAttribute`](./MinimumValueAttribute), [`OptimumAttribute`](./OptimumAttribute), [`ValueAttribute`](./ValueAttribute), [`ContentNode`](./ContentNode)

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
