# Progress

The `<progress>`element

``` swift
public struct Progress: ContentNode, ValueAttribute, MaximumValueAttribute 
```

## Inheritance

[`MaximumValueAttribute`](./MaximumValueAttribute), [`ValueAttribute`](./ValueAttribute), [`ContentNode`](./ContentNode)

## Initializers

### `init(content:)`

``` swift
public init(@HTMLBuilder content: () -> HTMLContent) 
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
