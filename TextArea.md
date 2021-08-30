# TextArea

``` swift
public struct TextArea: ContentNode, NameableAttribute, PlaceholderAttribute, RequiredAttribute, LocalizableNode 
```

## Inheritance

[`RequiredAttribute`](./RequiredAttribute), [`PlaceholderAttribute`](./PlaceholderAttribute), [`NameableAttribute`](./NameableAttribute), [`ContentNode`](./ContentNode), [`LocalizableNode`](./LocalizableNode)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
```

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

### `row(_:)`

``` swift
public func row(_ rows: Int) -> TextArea 
```

### `readOnly()`

``` swift
public func readOnly() -> TextArea 
```
