# Title

The `<title>`element

``` swift
public struct Title: ContentNode 
```

## Inheritance

[`ContentNode`](./ContentNode)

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
