# PreformattedText

The element represents a block of preformatted text.

``` swift
public struct PreformattedText: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-pre-element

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
public func accessKey(_ value: String) -> PreformattedText 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> PreformattedText 
```

### `autofocus()`

``` swift
public func autofocus() -> PreformattedText 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> PreformattedText 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> PreformattedText 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> PreformattedText 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> PreformattedText 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> PreformattedText 
```

### `hidden()`

``` swift
public func hidden() -> PreformattedText 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> PreformattedText 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> PreformattedText 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> PreformattedText 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> PreformattedText 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> PreformattedText 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> PreformattedText 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> PreformattedText 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> PreformattedText 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> PreformattedText 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> PreformattedText 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> PreformattedText 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> PreformattedText 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> PreformattedText 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> PreformattedText 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> PreformattedText 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> PreformattedText 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> PreformattedText 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> PreformattedText 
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
