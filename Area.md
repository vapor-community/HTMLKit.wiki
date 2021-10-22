# Area

The `<area>`element

``` swift
public struct Area: ContentNode, AlternativeAttribute, CoordinatesAttribute, ShapeAttribute, ReferenceAttribute, TargetAttribute, DownloadAttribute, PingAttribute, RelationshipAttribute, ReferrerPolicyAttribute 
```

## Inheritance

[`AlternativeAttribute`](./AlternativeAttribute), [`CoordinatesAttribute`](./CoordinatesAttribute), [`DownloadAttribute`](./DownloadAttribute), [`ReferenceAttribute`](./ReferenceAttribute), [`PingAttribute`](./PingAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`ShapeAttribute`](./ShapeAttribute), [`TargetAttribute`](./TargetAttribute), [`ContentNode`](./ContentNode)

## Nested Type Aliases

### `RelationshipTypes`

``` swift
public typealias RelationshipTypes = RelationshipType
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
