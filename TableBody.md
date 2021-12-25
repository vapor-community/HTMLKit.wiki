# TableBody

The element represents a block of rows in a table.

``` swift
public struct TableBody: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-tbody-element

## Inheritance

`GlobalAttributes`, [`HeightAttribute`](./HeightAttribute), [`WidthAttribute`](./WidthAttribute), [`AnyContent`](./AnyContent), [`TableElement`](./TableElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> TableBody 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> TableBody 
```

### `autofocus()`

``` swift
public func autofocus() -> TableBody 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> TableBody 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> TableBody 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> TableBody 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> TableBody 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> TableBody 
```

### `hidden()`

``` swift
public func hidden() -> TableBody 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> TableBody 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> TableBody 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> TableBody 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> TableBody 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> TableBody 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> TableBody 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> TableBody 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> TableBody 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> TableBody 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> TableBody 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> TableBody 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> TableBody 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> TableBody 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> TableBody 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> TableBody 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> TableBody 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> TableBody 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> TableBody 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> TableBody 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> TableBody 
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
