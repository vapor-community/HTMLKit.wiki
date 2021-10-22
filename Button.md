# Button

The `<button>`element

``` swift
public struct Button: ContentNode, DisabledAttribute, FormAttribute, FormActionAttribute, NameAttribute, TypeAttribute, ValueAttribute 
```

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`FormActionAttribute`](./FormActionAttribute), [`NameAttribute`](./NameAttribute), [`TypeAttribute`](./TypeAttribute), [`ValueAttribute`](./ValueAttribute), [`LocalizableNode`](./LocalizableNode), [`ContentNode`](./ContentNode)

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

### `type(_:)`

``` swift
public func type(_ type: ButtonType) -> Button 
```
