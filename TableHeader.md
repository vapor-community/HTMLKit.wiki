# TableHeader

``` swift
public struct TableHeader: ContentNode, SizableAttribute, LocalizableNode
```

## Inheritance

[`SizableAttribute`](./SizableAttribute), [`ContentNode`](./ContentNode), [`LocalizableNode`](./LocalizableNode)

## Initializers

### `init(builder:)`

``` swift
public init(builder: () -> HTML)
```

### `init(_:)`

``` swift
public init(_ localizedKey: String)
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B: Encodable
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTML = "")
```

## Properties

### `name`

``` swift
var name: String
```

### `attributes`

``` swift
var attributes: [HTMLAttribute] = []
```

### `content`

``` swift
var content: HTML
```
