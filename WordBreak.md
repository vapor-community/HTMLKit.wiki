# WordBreak

The element represents a line break opportunity.

``` swift
public struct WordBreak: EmptyNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-wbr-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`EmptyNode`](./EmptyNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> WordBreak 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> WordBreak 
```

### `autofocus()`

``` swift
public func autofocus() -> WordBreak 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> WordBreak 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> WordBreak 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> WordBreak 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> WordBreak 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> WordBreak 
```

### `hidden()`

``` swift
public func hidden() -> WordBreak 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> WordBreak 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> WordBreak 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> WordBreak 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> WordBreak 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> WordBreak 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> WordBreak 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> WordBreak 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> WordBreak 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> WordBreak 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> WordBreak 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> WordBreak 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> WordBreak 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> WordBreak 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> WordBreak 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> WordBreak 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> WordBreak 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> WordBreak 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> WordBreak 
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
