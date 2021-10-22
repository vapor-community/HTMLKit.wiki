# Form

The `<form>`element

``` swift
public struct Form: ContentNode, ActionAttribute, AutoCompleteAttribute, EncodingAttribute, MethodAttribute, NameAttribute, TargetAttribute, RelationshipAttribute 
```

## Inheritance

[`ActionAttribute`](./ActionAttribute), [`AutoCompleteAttribute`](./AutoCompleteAttribute), [`EncodingAttribute`](./EncodingAttribute), [`MethodAttribute`](./MethodAttribute), [`NameAttribute`](./NameAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`TargetAttribute`](./TargetAttribute), [`ContentNode`](./ContentNode)

## Nested Type Aliases

### `RelationshipTypes`

``` swift
public typealias RelationshipTypes = RelationshipType
```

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
