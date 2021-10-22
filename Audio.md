# Audio

The `<audio>`element

``` swift
public struct Audio: ContentNode, SourceAttribute, AutoPlayAttribute, LoopAttribute, MutedAttribute, ControlsAttribute 
```

## Inheritance

[`AutoPlayAttribute`](./AutoPlayAttribute), [`ControlsAttribute`](./ControlsAttribute), [`LoopAttribute`](./LoopAttribute), [`MutedAttribute`](./MutedAttribute), [`SourceAttribute`](./SourceAttribute), [`ContentNode`](./ContentNode)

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
