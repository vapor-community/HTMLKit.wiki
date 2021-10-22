# DataCell

The `<td>`element

``` swift
public struct DataCell: ContentNode, ColumnSpanAttribute, RowSpanAttribute, HeaderAttribute 
```

## Inheritance

[`ColumnSpanAttribute`](./ColumnSpanAttribute), [`HeaderAttribute`](./HeaderAttribute), [`RowSpanAttribute`](./RowSpanAttribute), [`ContentNode`](./ContentNode)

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
