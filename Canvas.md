# Canvas

The element represents a comment output.

``` swift
public struct Canvas: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-canvas-element

## Inheritance

[`WidthAttribute`](./WidthAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`HeightAttribute`](./HeightAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Canvas 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Canvas 
```

### `autofocus()`

``` swift
public func autofocus() -> Canvas 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Canvas 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Canvas 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Canvas 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Canvas 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Canvas 
```

### `hidden()`

``` swift
public func hidden() -> Canvas 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Canvas 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Canvas 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Canvas 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Canvas 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Canvas 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Canvas 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Canvas 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Canvas 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Canvas 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Canvas 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Canvas 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Canvas 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Canvas 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Canvas 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Canvas 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Canvas 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Canvas 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Canvas 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Canvas 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Canvas 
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
