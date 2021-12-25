# Superscript

The element represents a superscript.

``` swift
public struct Superscript: ContentNode, BodyElement 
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
public func accessKey(_ value: String) -> Superscript 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Superscript 
```

### `autofocus()`

``` swift
public func autofocus() -> Superscript 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Superscript 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Superscript 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Superscript 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Superscript 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Superscript 
```

### `hidden()`

``` swift
public func hidden() -> Superscript 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Superscript 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Superscript 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Superscript 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Superscript 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Superscript 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Superscript 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Superscript 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Superscript 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Superscript 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Superscript 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Superscript 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Superscript 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Superscript 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Superscript 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Superscript 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Superscript 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Superscript 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Superscript 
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
