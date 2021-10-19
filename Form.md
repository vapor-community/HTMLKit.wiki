# Form

The `<form>`element

``` swift
public struct Form: ContentNode, NameableAttribute, TargetableAttribute, FormableAttributes 
```

## Inheritance

[`NameableAttribute`](./NameableAttribute), [`TargetableAttribute`](./TargetableAttribute), [`FormableAttributes`](./FormableAttributes), [`ContentNode`](./ContentNode)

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
