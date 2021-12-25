# Head

The element contains the information about the document's content.

``` swift
public struct Head: ContentNode, HtmlElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-head-element

## Inheritance

[`AnyContent`](./AnyContent), `GlobalAttributes`, [`HtmlElement`](./HtmlElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<HeadElement> content: () -> [HeadElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Head 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Head 
```

### `autofocus()`

``` swift
public func autofocus() -> Head 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Head 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Head 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Head 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Head 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Head 
```

### `hidden()`

``` swift
public func hidden() -> Head 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Head 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Head 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Head 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Head 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Head 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Head 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Head 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Head 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Head 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Head 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Head 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Head 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Head 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Head 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Head 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Head 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Head 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Head 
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
