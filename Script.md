# Script

The `<script>`element

``` swift
public struct Script: ContentNode, TypableAttribute, MediaSourceableAttribute 
```

## Inheritance

[`TypableAttribute`](./TypableAttribute), [`MediaSourceableAttribute`](./MediaSourceableAttribute), [`ContentNode`](./ContentNode)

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
