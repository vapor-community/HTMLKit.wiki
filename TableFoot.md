# TableFoot

The element represents the block of rows that consist of the column summaries.

``` swift
public struct TableFoot: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-tfoot-element

## Inheritance

[`AnyContent`](./AnyContent), `GlobalAttributes`, [`TableElement`](./TableElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> TableFoot 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> TableFoot 
```

### `autofocus()`

``` swift
public func autofocus() -> TableFoot 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> TableFoot 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> TableFoot 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> TableFoot 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> TableFoot 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> TableFoot 
```

### `hidden()`

``` swift
public func hidden() -> TableFoot 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> TableFoot 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> TableFoot 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> TableFoot 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> TableFoot 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> TableFoot 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> TableFoot 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> TableFoot 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> TableFoot 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> TableFoot 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> TableFoot 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> TableFoot 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> TableFoot 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> TableFoot 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> TableFoot 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> TableFoot 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> TableFoot 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> TableFoot 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> TableFoot 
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
