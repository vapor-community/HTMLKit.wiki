# Time

The element represents its contents, along with a machine-readable form of those contents in the datetime attribute.

``` swift
public struct Time: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-time-element

## Inheritance

[`DateTimeAttribute`](./DateTimeAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Time 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Time 
```

### `autofocus()`

``` swift
public func autofocus() -> Time 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Time 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Time 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Time 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Time 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Time 
```

### `hidden()`

``` swift
public func hidden() -> Time 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Time 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Time 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Time 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Time 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Time 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Time 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Time 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Time 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Time 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Time 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Time 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Time 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Time 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Time 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Time 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Time 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Time 
```

### `dateTime(_:)`

``` swift
public func dateTime(_ value: String) -> Time 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Time 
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
