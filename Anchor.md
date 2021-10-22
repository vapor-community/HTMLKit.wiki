# Anchor

The `<a>`element

``` swift
public struct Anchor: ContentNode, DownloadAttribute, ReferenceAttribute, ReferenceLanguageAttribute, MediaAttribute, PingAttribute, ReferrerPolicyAttribute, RelationshipAttribute, TargetAttribute, TypeAttribute 
```

## Inheritance

[`DownloadAttribute`](./DownloadAttribute), [`ReferenceAttribute`](./ReferenceAttribute), [`ReferenceLanguageAttribute`](./ReferenceLanguageAttribute), [`MediaAttribute`](./MediaAttribute), [`PingAttribute`](./PingAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`TargetAttribute`](./TargetAttribute), [`TypeAttribute`](./TypeAttribute), [`LocalizableNode`](./LocalizableNode), [`ContentNode`](./ContentNode)

## Initializers

### `init(builder:)`

``` swift
public init(@HTMLBuilder builder: () -> HTMLContent) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTMLContent = "") 
```

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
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

## Methods

### `mail(to:)`

``` swift
public func mail(to email: String) -> Anchor 
```
