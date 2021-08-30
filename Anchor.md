# Anchor

The <a> tag defines a hyperlink, which is used to link from one page to another.

``` swift
public struct Anchor: ContentNode, TypableAttribute, HyperlinkReferenceAttribute, LocalizableNode, RelationshipAttribute 
```

## Inheritance

[`TypableAttribute`](./TypableAttribute), [`HyperlinkReferenceAttribute`](./HyperlinkReferenceAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`ContentNode`](./ContentNode), [`LocalizableNode`](./LocalizableNode)

## Initializers

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

### `init(builder:)`

``` swift
public init(@HTMLBuilder builder: () -> HTML) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTML = "") 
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
public var content: HTML
```

## Methods

### `mail(to:)`

``` swift
public func mail(to email: String) -> Anchor 
```
