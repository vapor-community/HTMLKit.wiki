# Legend

The element represents a caption for the rest of the contents of a fieldset.

``` swift
public struct Legend: ContentNode, InputElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-legend-element

## Inheritance

[`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`InputElement`](./InputElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Legend 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Legend 
```

### `autofocus()`

``` swift
public func autofocus() -> Legend 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Legend 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Legend 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Legend 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Legend 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Legend 
```

### `hidden()`

``` swift
public func hidden() -> Legend 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Legend 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Legend 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Legend 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Legend 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Legend 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Legend 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Legend 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Legend 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Legend 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Legend 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Legend 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Legend 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Legend 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Legend 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Legend 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Legend 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Legend 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Legend 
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
