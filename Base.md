# Base

The element specifies the document base url.

``` swift
public struct Base: EmptyNode, HeadElement 
```

## Description

There must be no more than one base element per document.

## References

https://html.spec.whatwg.org/\#the-base-element

## Inheritance

[`ReferenceAttribute`](./ReferenceAttribute), [`AnyContent`](./AnyContent), `GlobalAttributes`, [`TargetAttribute`](./TargetAttribute), [`HeadElement`](./HeadElement), [`EmptyNode`](./EmptyNode), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Base 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Base 
```

### `autofocus()`

``` swift
public func autofocus() -> Base 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Base 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Base 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Base 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Base 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Base 
```

### `hidden()`

``` swift
public func hidden() -> Base 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Base 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Base 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Base 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Base 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Base 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Base 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Base 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Base 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Base 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Base 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Base 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Base 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Base 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Base 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Base 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Base 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Base 
```

### `reference(_:)`

``` swift
public func reference(_ value: String) -> Base 
```

### `reference(_:)`

``` swift
public func reference(_ value: TemplateValue<String>) -> Base 
```

### `target(_:)`

``` swift
public func target(_ type: Target) -> Base 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Base 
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
