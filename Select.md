# Select

The `<select>`element

``` swift
public struct Select: ContentNode, AutoCompleteAttribute, DisabledAttribute, FormAttribute, MultipleAttribute, NameAttribute, RequiredAttribute, SizeAttribute 
```

## Inheritance

[`AutoCompleteAttribute`](./AutoCompleteAttribute), [`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`MultipleAttribute`](./MultipleAttribute), [`NameAttribute`](./NameAttribute), [`RequiredAttribute`](./RequiredAttribute), [`SizeAttribute`](./SizeAttribute), [`ContentNode`](./ContentNode)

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
