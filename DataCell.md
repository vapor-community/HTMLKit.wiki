# DataCell

The element represents a data cell in a table.

``` swift
public struct DataCell: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-td-element

## Inheritance

[`ColumnSpanAttribute`](./ColumnSpanAttribute), [`HeaderAttribute`](./HeaderAttribute), [`RowSpanAttribute`](./RowSpanAttribute), [`AnyContent`](./AnyContent), [`TableElement`](./TableElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> DataCell 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> DataCell 
```

### `autofocus()`

``` swift
public func autofocus() -> DataCell 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> DataCell 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> DataCell 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> DataCell 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> DataCell 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> DataCell 
```

### `hidden()`

``` swift
public func hidden() -> DataCell 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> DataCell 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> DataCell 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> DataCell 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> DataCell 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> DataCell 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> DataCell 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> DataCell 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> DataCell 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> DataCell 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> DataCell 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> DataCell 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> DataCell 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> DataCell 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> DataCell 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> DataCell 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> DataCell 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> DataCell 
```

### `columnSpan(_:)`

``` swift
public func columnSpan(_ size: Int) -> DataCell 
```

### `rowSpan(_:)`

``` swift
public func rowSpan(_ size: Int) -> DataCell 
```

### `headers(_:)`

``` swift
public func headers(_ value: String) -> DataCell 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> DataCell 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```

### `modify(if:element:)`

``` swift
public func modify(if condition: Bool, element: (Self) -> Self) -> Self 
```

### `modify(unwrap:element:)`

``` swift
public func modify<T>(unwrap value: TemplateValue<T?>, element: (Self, TemplateValue<T>) -> Self) -> Self 
```
