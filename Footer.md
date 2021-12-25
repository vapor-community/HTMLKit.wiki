# Footer

The element represents a footer.

``` swift
public struct Footer: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-footer-element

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
public func accessKey(_ value: String) -> Footer 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Footer 
```

### `autofocus()`

``` swift
public func autofocus() -> Footer 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Footer 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Footer 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Footer 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Footer 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Footer 
```

### `hidden()`

``` swift
public func hidden() -> Footer 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Footer 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Footer 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Footer 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Footer 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Footer 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Footer 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Footer 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Footer 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Footer 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Footer 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Footer 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Footer 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Footer 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Footer 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Footer 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Footer 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Footer 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Footer 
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
