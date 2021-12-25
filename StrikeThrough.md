# StrikeThrough

The element represents contents that are no longer accurate or no longer relevant.

``` swift
public struct StrikeThrough: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-s-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable), [`Localizable`](./Localizable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> StrikeThrough 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> StrikeThrough 
```

### `autofocus()`

``` swift
public func autofocus() -> StrikeThrough 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> StrikeThrough 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> StrikeThrough 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> StrikeThrough 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> StrikeThrough 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> StrikeThrough 
```

### `hidden()`

``` swift
public func hidden() -> StrikeThrough 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> StrikeThrough 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> StrikeThrough 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> StrikeThrough 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> StrikeThrough 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> StrikeThrough 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> StrikeThrough 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> StrikeThrough 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> StrikeThrough 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> StrikeThrough 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> StrikeThrough 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> StrikeThrough 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> StrikeThrough 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> StrikeThrough 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> StrikeThrough 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> StrikeThrough 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> StrikeThrough 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> StrikeThrough 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> StrikeThrough 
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
