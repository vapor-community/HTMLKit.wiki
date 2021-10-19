# Meta

The `<meta />`element

``` swift
public struct Meta: EmptyNode, NameableAttribute, ContentableAttribute 
```

## Inheritance

[`NameableAttribute`](./NameableAttribute), [`ContentableAttribute`](./ContentableAttribute), [`EmptyNode`](./EmptyNode)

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
