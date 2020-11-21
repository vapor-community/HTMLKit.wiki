# Script

``` swift
public struct Script: ContentNode, TypableAttribute, MediaSourceableAttribute
```

## Inheritance

[`TypableAttribute`](./TypableAttribute), [`MediaSourceableAttribute`](./MediaSourceableAttribute), [`ContentNode`](./ContentNode)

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
