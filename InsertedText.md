# InsertedText

The `<ins>`element

``` swift
public struct InsertedText: ContentNode, CiteAttribute, DateTimeAttribute 
```

## Inheritance

[`CiteAttribute`](./CiteAttribute), [`DateTimeAttribute`](./DateTimeAttribute), [`ContentNode`](./ContentNode)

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
