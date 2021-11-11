# Video

The `<video>`element

``` swift
public struct Video: ContentNode, SourceAttribute, AutoPlayAttribute, LoopAttribute, MutedAttribute, ControlsAttribute, WidthAttribute, HeightAttribute 
```

## Inheritance

[`AutoPlayAttribute`](./AutoPlayAttribute), [`ControlsAttribute`](./ControlsAttribute), [`HeightAttribute`](./HeightAttribute), [`LoopAttribute`](./LoopAttribute), [`MutedAttribute`](./MutedAttribute), [`SourceAttribute`](./SourceAttribute), [`WidthAttribute`](./WidthAttribute), [`ContentNode`](./ContentNode)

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
