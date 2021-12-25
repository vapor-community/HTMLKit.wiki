# Header

The element represents a header.

``` swift
public struct Header: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-header-element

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
public func accessKey(_ value: String) -> Header 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Header 
```

### `autofocus()`

``` swift
public func autofocus() -> Header 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Header 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Header 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Header 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Header 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Header 
```

### `hidden()`

``` swift
public func hidden() -> Header 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Header 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Header 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Header 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Header 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Header 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Header 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Header 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Header 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Header 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Header 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Header 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Header 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Header 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Header 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Header 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Header 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Header 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Header 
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
