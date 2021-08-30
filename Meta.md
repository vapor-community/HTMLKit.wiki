# Meta

``` swift
public struct Meta: DatableNode, NameableAttribute, ContentableAttribute 
```

## Inheritance

[`NameableAttribute`](./NameableAttribute), [`ContentableAttribute`](./ContentableAttribute), [`DatableNode`](./DatableNode)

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
