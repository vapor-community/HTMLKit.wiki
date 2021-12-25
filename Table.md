# Table

The element represents a comment output.

``` swift
public struct Table: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-table-element

## Inheritance

[`HeightAttribute`](./HeightAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`WidthAttribute`](./WidthAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<TableElement> content: () -> [TableElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Table 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Table 
```

### `autofocus()`

``` swift
public func autofocus() -> Table 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Table 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Table 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Table 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Table 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Table 
```

### `hidden()`

``` swift
public func hidden() -> Table 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Table 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Table 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Table 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Table 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Table 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Table 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Table 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Table 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Table 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Table 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Table 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Table 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Table 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Table 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Table 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Table 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Table 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Table 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Table 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Table 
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
