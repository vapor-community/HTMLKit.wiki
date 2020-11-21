# Form

``` swift
public struct Form: ContentNode, NameableAttribute, TargetableAttribute, FormableAttributes
```

## Inheritance

[`NameableAttribute`](./NameableAttribute), [`TargetableAttribute`](./TargetableAttribute), [`ContentNode`](./ContentNode), [`FormableAttributes`](./FormableAttributes)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
```

## Initializers

### `init(builder:)`

``` swift
public init(builder: () -> HTML)
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTML = "")
```

## Properties

### `name`

``` swift
var name: String
```

### `attributes`

``` swift
var attributes: [HTMLAttribute] = []
```

### `content`

``` swift
var content: HTML
```
