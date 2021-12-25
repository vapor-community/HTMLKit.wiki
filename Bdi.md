# Bdi

The element represents a span of text that is to be isolated from its surroundings for the purposes of bidirectional text formatting.

``` swift
public struct Bdi: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-bdi-element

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
public func accessKey(_ value: String) -> Bdi 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Bdi 
```

### `autofocus()`

``` swift
public func autofocus() -> Bdi 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Bdi 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Bdi 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Bdi 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Bdi 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Bdi 
```

### `hidden()`

``` swift
public func hidden() -> Bdi 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Bdi 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Bdi 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Bdi 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Bdi 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Bdi 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Bdi 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Bdi 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Bdi 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Bdi 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Bdi 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Bdi 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Bdi 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Bdi 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Bdi 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Bdi 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Bdi 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Bdi 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Bdi 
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
