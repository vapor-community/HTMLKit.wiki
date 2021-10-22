# Details

The `<details>`element

``` swift
public struct Details: ContentNode, OpenAttribute 
```

## Inheritance

[`OpenAttribute`](./OpenAttribute), [`ContentNode`](./ContentNode)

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
