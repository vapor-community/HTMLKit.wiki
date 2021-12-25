# Emphasize

The element provides typographic emphasis.

``` swift
public struct Emphasize: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-em-element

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
public func accessKey(_ value: String) -> Emphasize 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Emphasize 
```

### `autofocus()`

``` swift
public func autofocus() -> Emphasize 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Emphasize 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Emphasize 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Emphasize 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Emphasize 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Emphasize 
```

### `hidden()`

``` swift
public func hidden() -> Emphasize 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Emphasize 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Emphasize 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Emphasize 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Emphasize 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Emphasize 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Emphasize 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Emphasize 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Emphasize 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Emphasize 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Emphasize 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Emphasize 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Emphasize 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Emphasize 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Emphasize 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Emphasize 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Emphasize 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Emphasize 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Emphasize 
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
