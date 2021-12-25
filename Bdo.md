# Bdo

The element represents explicit text directionality formatting control.

``` swift
public struct Bdo: EmptyNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-bdo-element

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
public func accessKey(_ value: String) -> Bdo 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Bdo 
```

### `autofocus()`

``` swift
public func autofocus() -> Bdo 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Bdo 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Bdo 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Bdo 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Bdo 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Bdo 
```

### `hidden()`

``` swift
public func hidden() -> Bdo 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Bdo 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Bdo 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Bdo 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Bdo 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Bdo 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Bdo 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Bdo 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Bdo 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Bdo 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Bdo 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Bdo 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Bdo 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Bdo 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Bdo 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Bdo 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Bdo 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Bdo 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Bdo 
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
