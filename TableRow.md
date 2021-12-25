# TableRow

The element represents a row of cells in a table.

``` swift
public struct TableRow: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-tr-element

## Inheritance

[`HeightAttribute`](./HeightAttribute), [`WidthAttribute`](./WidthAttribute), [`AnyContent`](./AnyContent), [`TableElement`](./TableElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> TableRow 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> TableRow 
```

### `autofocus()`

``` swift
public func autofocus() -> TableRow 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> TableRow 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> TableRow 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> TableRow 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> TableRow 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> TableRow 
```

### `hidden()`

``` swift
public func hidden() -> TableRow 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> TableRow 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> TableRow 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> TableRow 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> TableRow 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> TableRow 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> TableRow 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> TableRow 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> TableRow 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> TableRow 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> TableRow 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> TableRow 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> TableRow 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> TableRow 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> TableRow 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> TableRow 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> TableRow 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> TableRow 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> TableRow 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> TableRow 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> TableRow 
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
