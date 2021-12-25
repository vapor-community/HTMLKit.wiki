# LineBreak

The element represents a line break.

``` swift
public struct LineBreak: EmptyNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-br-element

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
public func accessKey(_ value: String) -> LineBreak 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> LineBreak 
```

### `autofocus()`

``` swift
public func autofocus() -> LineBreak 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> LineBreak 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> LineBreak 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> LineBreak 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> LineBreak 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> LineBreak 
```

### `hidden()`

``` swift
public func hidden() -> LineBreak 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> LineBreak 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> LineBreak 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> LineBreak 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> LineBreak 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> LineBreak 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> LineBreak 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> LineBreak 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> LineBreak 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> LineBreak 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> LineBreak 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> LineBreak 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> LineBreak 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> LineBreak 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> LineBreak 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> LineBreak 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> LineBreak 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> LineBreak 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> LineBreak 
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
