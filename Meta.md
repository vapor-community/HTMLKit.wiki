# Meta

The `<meta />`element

``` swift
public struct Meta: EmptyNode, ContentAttribute, NameAttribute 
```

## Inheritance

[`ContentAttribute`](./ContentAttribute), [`NameAttribute`](./NameAttribute), [`EmptyNode`](./EmptyNode)

## Initializers

### `init(attributes:)`

``` swift
public init(attributes: [HTMLAttribute] = []) 
```

## Properties

### `name`

``` swift
public var name: String 
```

### `attributes`

``` swift
public var attributes: [HTMLAttribute]
```

## Methods

### `property(_:)`

``` swift
public func property(_ property: String) -> Meta 
```
