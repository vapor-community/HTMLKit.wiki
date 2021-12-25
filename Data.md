# Data

The element represents a comment output.

``` swift
public struct Data: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-data-element

## Inheritance

[`ContentNode`](./ContentNode), `GlobalAttributes`, [`ValueAttribute`](./ValueAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Data 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Data 
```

### `autofocus()`

``` swift
public func autofocus() -> Data 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Data 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Data 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Data 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Data 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Data 
```

### `hidden()`

``` swift
public func hidden() -> Data 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Data 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Data 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Data 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Data 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Data 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Data 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Data 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Data 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Data 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Data 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Data 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Data 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Data 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Data 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Data 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Data 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Data 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> Data 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> Data 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Data 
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
