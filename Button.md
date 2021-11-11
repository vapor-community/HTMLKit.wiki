# Button

The `<button>`element

``` swift
public struct Button: ContentNode, DisabledAttribute, FormAttribute, FormActionAttribute, NameAttribute, TypeAttribute, ValueAttribute 
```

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`FormActionAttribute`](./FormActionAttribute), [`NameAttribute`](./NameAttribute), [`TypeAttribute`](./TypeAttribute), [`ValueAttribute`](./ValueAttribute), [`ContentNode`](./ContentNode), [`Localizable`](./Localizable)

## Initializers

### `init(content:)`

``` swift
public init(@HTMLBuilder content: () -> HTMLContent) 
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
