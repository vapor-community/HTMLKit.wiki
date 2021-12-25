# Column

The element represents a column in a table.

``` swift
public struct Column: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-col-element

## Inheritance

[`AnyContent`](./AnyContent), [`TableElement`](./TableElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`SpanAttribute`](./SpanAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Column 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Column 
```

### `autofocus()`

``` swift
public func autofocus() -> Column 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Column 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Column 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Column 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Column 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Column 
```

### `hidden()`

``` swift
public func hidden() -> Column 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Column 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Column 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Column 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Column 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Column 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Column 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Column 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Column 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Column 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Column 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Column 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Column 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Column 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Column 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Column 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Column 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Column 
```

### `span(_:)`

``` swift
public func span(_ size: Int) -> Column 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Column 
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
