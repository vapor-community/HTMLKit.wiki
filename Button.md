# Button

``` swift
public struct Button: ContentNode, TypableAttribute, NameableAttribute, LocalizableNode 
```

## Inheritance

[`TypableAttribute`](./TypableAttribute), [`NameableAttribute`](./NameableAttribute), [`ContentNode`](./ContentNode), [`LocalizableNode`](./LocalizableNode)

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

### `type(_:)`

``` swift
public func type(_ type: ButtonType) -> Button 
```
