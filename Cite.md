# Cite

The element specifies a citation.

``` swift
public struct Cite: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-cite-element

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
public func accessKey(_ value: String) -> Cite 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Cite 
```

### `autofocus()`

``` swift
public func autofocus() -> Cite 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Cite 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Cite 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Cite 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Cite 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Cite 
```

### `hidden()`

``` swift
public func hidden() -> Cite 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Cite 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Cite 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Cite 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Cite 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Cite 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Cite 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Cite 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Cite 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Cite 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Cite 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Cite 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Cite 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Cite 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Cite 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Cite 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Cite 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Cite 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Cite 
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
