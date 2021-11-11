# InlineFrame

The `<iframe>`element

``` swift
public struct InlineFrame: ContentNode, SourceAttribute, NameAttribute, WidthAttribute, HeightAttribute, ReferrerPolicyAttribute 
```

## Inheritance

[`HeightAttribute`](./HeightAttribute), [`NameAttribute`](./NameAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`SourceAttribute`](./SourceAttribute), [`WidthAttribute`](./WidthAttribute), [`ContentNode`](./ContentNode)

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
