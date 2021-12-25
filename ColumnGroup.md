# ColumnGroup

The element specifies a group of one or more columns.

``` swift
public struct ColumnGroup: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-colgroup-element

## Inheritance

[`SpanAttribute`](./SpanAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`TableElement`](./TableElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> ColumnGroup 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> ColumnGroup 
```

### `autofocus()`

``` swift
public func autofocus() -> ColumnGroup 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> ColumnGroup 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> ColumnGroup 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> ColumnGroup 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> ColumnGroup 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> ColumnGroup 
```

### `hidden()`

``` swift
public func hidden() -> ColumnGroup 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> ColumnGroup 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> ColumnGroup 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> ColumnGroup 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> ColumnGroup 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> ColumnGroup 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> ColumnGroup 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> ColumnGroup 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> ColumnGroup 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> ColumnGroup 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> ColumnGroup 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> ColumnGroup 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> ColumnGroup 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> ColumnGroup 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> ColumnGroup 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> ColumnGroup 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> ColumnGroup 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> ColumnGroup 
```

### `span(_:)`

``` swift
public func span(_ size: Int) -> ColumnGroup 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> ColumnGroup 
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
