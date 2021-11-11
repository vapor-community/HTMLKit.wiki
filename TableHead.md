# TableHead

The `<thead>`element

``` swift
public struct TableHead: ContentNode, WidthAttribute, HeightAttribute 
```

## Inheritance

[`HeightAttribute`](./HeightAttribute), [`WidthAttribute`](./WidthAttribute), [`ContentNode`](./ContentNode)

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
