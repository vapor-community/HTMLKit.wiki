# Division

The element is used to represent different kinds of containers.

``` swift
public struct Division: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-div-element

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
public func accessKey(_ value: String) -> Division 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Division 
```

### `autofocus()`

``` swift
public func autofocus() -> Division 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Division 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Division 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Division 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Division 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Division 
```

### `hidden()`

``` swift
public func hidden() -> Division 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Division 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Division 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Division 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Division 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Division 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Division 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Division 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Division 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Division 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Division 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Division 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Division 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Division 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Division 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Division 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Division 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Division 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Division 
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
