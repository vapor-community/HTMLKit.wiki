# Address

The element represents the contact information.

``` swift
public struct Address: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-address-element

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
public func accessKey(_ value: String) -> Address 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Address 
```

### `autofocus()`

``` swift
public func autofocus() -> Address 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Address 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Address 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Address 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Address 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Address 
```

### `hidden()`

``` swift
public func hidden() -> Address 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Address 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Address 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Address 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Address 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Address 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Address 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Address 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Address 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Address 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Address 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Address 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Address 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Address 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Address 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Address 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Address 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Address 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Address 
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
