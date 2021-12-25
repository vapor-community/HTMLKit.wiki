# Section

The element represents a generic section of the document.

``` swift
public struct Section: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-section-element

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
public func accessKey(_ value: String) -> Section 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Section 
```

### `autofocus()`

``` swift
public func autofocus() -> Section 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Section 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Section 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Section 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Section 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Section 
```

### `hidden()`

``` swift
public func hidden() -> Section 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Section 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Section 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Section 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Section 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Section 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Section 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Section 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Section 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Section 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Section 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Section 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Section 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Section 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Section 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Section 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Section 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Section 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Section 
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
