# TextArea

The `<textarea>`element

``` swift
public struct TextArea: ContentNode, NameableAttribute, PlaceholderAttribute, RequiredAttribute 
```

## Inheritance

[`RequiredAttribute`](./RequiredAttribute), [`PlaceholderAttribute`](./PlaceholderAttribute), [`NameableAttribute`](./NameableAttribute), [`LocalizableNode`](./LocalizableNode), [`ContentNode`](./ContentNode)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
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

### `row(_:)`

``` swift
public func row(_ rows: Int) -> TextArea 
```

### `readOnly()`

``` swift
public func readOnly() -> TextArea 
```
