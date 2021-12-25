# Definition

The element represents a comment output.

``` swift
public struct Definition: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-dfn-element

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
public func accessKey(_ value: String) -> Definition 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Definition 
```

### `autofocus()`

``` swift
public func autofocus() -> Definition 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Definition 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Definition 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Definition 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Definition 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Definition 
```

### `hidden()`

``` swift
public func hidden() -> Definition 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Definition 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Definition 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Definition 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Definition 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Definition 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Definition 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Definition 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Definition 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Definition 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Definition 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Definition 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Definition 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Definition 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Definition 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Definition 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Definition 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Definition 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Definition 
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
