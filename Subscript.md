# Subscript

The element represents a subscript.

``` swift
public struct Subscript: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-sub-and-sup-elements

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Subscript 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Subscript 
```

### `autofocus()`

``` swift
public func autofocus() -> Subscript 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Subscript 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Subscript 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Subscript 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Subscript 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Subscript 
```

### `hidden()`

``` swift
public func hidden() -> Subscript 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Subscript 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Subscript 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Subscript 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Subscript 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Subscript 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Subscript 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Subscript 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Subscript 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Subscript 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Subscript 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Subscript 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Subscript 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Subscript 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Subscript 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Subscript 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Subscript 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Subscript 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Subscript 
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
