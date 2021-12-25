# NoScript

The element represents a caption for the rest of the contents of a fieldset.

``` swift
public struct NoScript: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-template-element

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
public func accessKey(_ value: String) -> NoScript 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> NoScript 
```

### `autofocus()`

``` swift
public func autofocus() -> NoScript 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> NoScript 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> NoScript 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> NoScript 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> NoScript 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> NoScript 
```

### `hidden()`

``` swift
public func hidden() -> NoScript 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> NoScript 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> NoScript 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> NoScript 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> NoScript 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> NoScript 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> NoScript 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> NoScript 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> NoScript 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> NoScript 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> NoScript 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> NoScript 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> NoScript 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> NoScript 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> NoScript 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> NoScript 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> NoScript 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> NoScript 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> NoScript 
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
