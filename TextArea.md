# TextArea

The `<textarea>`element

``` swift
public struct TextArea: ContentNode, AutoCompleteAttribute, ColumnsAttribute, DisabledAttribute, FormAttribute, MaximumLengthAttribute, MinimumLengthAttribute, NameAttribute, PlaceholderAttribute, ReadyOnlyAttribute, RequiredAttribute, RowsAttribute, WrapAttribute 
```

## Inheritance

[`AutoCompleteAttribute`](./AutoCompleteAttribute), [`ColumnsAttribute`](./ColumnsAttribute), [`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`MaximumLengthAttribute`](./MaximumLengthAttribute), [`MinimumLengthAttribute`](./MinimumLengthAttribute), [`NameAttribute`](./NameAttribute), [`PlaceholderAttribute`](./PlaceholderAttribute), [`ReadyOnlyAttribute`](./ReadyOnlyAttribute), [`RequiredAttribute`](./RequiredAttribute), [`RowsAttribute`](./RowsAttribute), [`WrapAttribute`](./WrapAttribute), [`ContentNode`](./ContentNode)

## Initializers

### `init(content:)`

``` swift
public init(content: () -> String) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: String = "") 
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
public var content: String
```
