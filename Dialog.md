# Dialog

The element defines a dialog box or window.

``` swift
public struct Dialog: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-dialog-element

## Inheritance

[`OpenAttribute`](./OpenAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Dialog 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Dialog 
```

### `autofocus()`

``` swift
public func autofocus() -> Dialog 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Dialog 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Dialog 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Dialog 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Dialog 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Dialog 
```

### `hidden()`

``` swift
public func hidden() -> Dialog 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Dialog 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Dialog 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Dialog 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Dialog 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Dialog 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Dialog 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Dialog 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Dialog 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Dialog 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Dialog 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Dialog 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Dialog 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Dialog 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Dialog 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Dialog 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Dialog 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Dialog 
```

### `isOpen(_:)`

``` swift
public func isOpen(_ condition: Bool) -> Dialog 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Dialog 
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
