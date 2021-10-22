# Object

The `<object>`element

``` swift
public struct Object: ContentNode, DataAttribute, TypeAttribute, NameAttribute, FormAttribute, WidthAttribute, HeightAttribute 
```

## Inheritance

[`DataAttribute`](./DataAttribute), [`FormAttribute`](./FormAttribute), [`HeightAttribute`](./HeightAttribute), [`NameAttribute`](./NameAttribute), [`TypeAttribute`](./TypeAttribute), [`WidthAttribute`](./WidthAttribute), [`ContentNode`](./ContentNode)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
```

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
