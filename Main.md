# Main

The element represents the dominant contents of the document.

``` swift
public struct Main: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-main-element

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
public func accessKey(_ value: String) -> Main 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Main 
```

### `autofocus()`

``` swift
public func autofocus() -> Main 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Main 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Main 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Main 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Main 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Main 
```

### `hidden()`

``` swift
public func hidden() -> Main 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Main 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Main 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Main 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Main 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Main 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Main 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Main 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Main 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Main 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Main 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Main 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Main 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Main 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Main 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Main 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Main 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Main 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Main 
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
