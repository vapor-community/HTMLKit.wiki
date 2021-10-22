# Parameter

The `<param />`element

``` swift
public struct Parameter: EmptyNode, NameAttribute, ValueAttribute 
```

## Inheritance

[`NameAttribute`](./NameAttribute), [`ValueAttribute`](./ValueAttribute), [`EmptyNode`](./EmptyNode)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
```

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
