# Image

The `<img />`element

``` swift
public struct Image: EmptyNode, AlternativeAttribute, SourceAttribute, SizesAttribute, WidthAttribute, HeightAttribute, ReferrerPolicyAttribute 
```

## Inheritance

[`AlternativeAttribute`](./AlternativeAttribute), [`HeightAttribute`](./HeightAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`SizesAttribute`](./SizesAttribute), [`SourceAttribute`](./SourceAttribute), [`WidthAttribute`](./WidthAttribute), [`EmptyNode`](./EmptyNode)

## Initializers

### `init(attributes:)`

``` swift
public init(attributes: [HTMLAttribute] = []) 
```

### `init(source:)`

``` swift
public init(source: String) 
```

### `init(source:)`

``` swift
public init(source: TemplateValue<String>) 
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

### `alt(_:)`

``` swift
public func alt(_ text: HTMLContent) -> Image 
```
