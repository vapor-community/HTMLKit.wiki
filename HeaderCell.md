# HeaderCell

The `<th>`element

``` swift
public struct HeaderCell: ContentNode, ColumnSpanAttribute, RowSpanAttribute, HeaderAttribute, ScopeAttribute 
```

## Inheritance

[`ColumnSpanAttribute`](./ColumnSpanAttribute), [`HeaderAttribute`](./HeaderAttribute), [`RowSpanAttribute`](./RowSpanAttribute), [`ScopeAttribute`](./ScopeAttribute), [`ContentNode`](./ContentNode), [`Localizable`](./Localizable)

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
