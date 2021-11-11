# OrderedList

The `<ol>`element

``` swift
public struct OrderedList: ContentNode, ReversedAttribute, StartAttribute, TypeAttribute 
```

## Inheritance

[`ReversedAttribute`](./ReversedAttribute), [`StartAttribute`](./StartAttribute), [`TypeAttribute`](./TypeAttribute), [`ContentNode`](./ContentNode)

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
