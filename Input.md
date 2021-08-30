# Input

``` swift
public struct Input: DatableNode, TypableAttribute, MediaSourceableAttribute, NameableAttribute, SizableAttribute, ValueableAttribute, PlaceholderAttribute, RequiredAttribute, LengthAttribute, PatternAttribute 
```

## Inheritance

[`TypableAttribute`](./TypableAttribute), [`SizableAttribute`](./SizableAttribute), [`ValueableAttribute`](./ValueableAttribute), [`RequiredAttribute`](./RequiredAttribute), [`PlaceholderAttribute`](./PlaceholderAttribute), [`MediaSourceableAttribute`](./MediaSourceableAttribute), [`NameableAttribute`](./NameableAttribute), [`DatableNode`](./DatableNode), [`LengthAttribute`](./LengthAttribute), [`PatternAttribute`](./PatternAttribute)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
```

## Initializers

### `init(type:id:)`

``` swift
public init(type: Types, id: HTML) 
```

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

### `type(_:)`

``` swift
public func type(_ type: Types) -> Input 
```

### `isChecked(_:)`

``` swift
public func isChecked(_ condition: Conditionable) -> Input 
```
