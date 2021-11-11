# Script

The `<script>`element

``` swift
public struct Script: ContentNode, AsyncAttribute, ReferrerPolicyAttribute, SourceAttribute, TypeAttribute 
```

## Inheritance

[`AsyncAttribute`](./AsyncAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`SourceAttribute`](./SourceAttribute), [`TypeAttribute`](./TypeAttribute), [`ContentNode`](./ContentNode)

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
