# Output

The `<output>`element

``` swift
public struct Output: ContentNode, ForAttribute, FormAttribute, NameAttribute 
```

## Inheritance

[`ForAttribute`](./ForAttribute), [`FormAttribute`](./FormAttribute), [`NameAttribute`](./NameAttribute), [`ContentNode`](./ContentNode)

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
