# Details

The element represents a disclosure widget from which the user can obtain additional information or controls.

``` swift
public struct Details: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-details-element

## Inheritance

[`OpenAttribute`](./OpenAttribute), [`ToggleEventAttribute`](./ToggleEventAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `onToggle(_:)`

``` swift
public func onToggle(_ value: String) -> Details 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Details 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Details 
```

### `autofocus()`

``` swift
public func autofocus() -> Details 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Details 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Details 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Details 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Details 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Details 
```

### `hidden()`

``` swift
public func hidden() -> Details 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Details 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Details 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Details 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Details 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Details 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Details 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Details 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Details 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Details 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Details 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Details 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Details 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Details 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Details 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Details 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Details 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Details 
```

### `isOpen(_:)`

``` swift
public func isOpen(_ condition: Bool) -> Details 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Details 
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
