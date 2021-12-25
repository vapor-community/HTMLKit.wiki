# HorizontalRule

The element is used for horizontal rules that act as dividers between sections.

``` swift
public struct HorizontalRule: EmptyNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-hr-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`EmptyNode`](./EmptyNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> HorizontalRule 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> HorizontalRule 
```

### `autofocus()`

``` swift
public func autofocus() -> HorizontalRule 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> HorizontalRule 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> HorizontalRule 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> HorizontalRule 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> HorizontalRule 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> HorizontalRule 
```

### `hidden()`

``` swift
public func hidden() -> HorizontalRule 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> HorizontalRule 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> HorizontalRule 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> HorizontalRule 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> HorizontalRule 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> HorizontalRule 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> HorizontalRule 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> HorizontalRule 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> HorizontalRule 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> HorizontalRule 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> HorizontalRule 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> HorizontalRule 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> HorizontalRule 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> HorizontalRule 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> HorizontalRule 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> HorizontalRule 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> HorizontalRule 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> HorizontalRule 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> HorizontalRule 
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
