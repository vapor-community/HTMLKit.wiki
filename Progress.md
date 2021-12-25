# Progress

The element represents the completion progress of a task.

``` swift
public struct Progress: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-progress-element

## Inheritance

[`ValueAttribute`](./ValueAttribute), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`MaximumValueAttribute`](./MaximumValueAttribute), [`AnyContent`](./AnyContent), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Progress 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Progress 
```

### `autofocus()`

``` swift
public func autofocus() -> Progress 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Progress 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Progress 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Progress 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Progress 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Progress 
```

### `hidden()`

``` swift
public func hidden() -> Progress 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Progress 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Progress 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Progress 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Progress 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Progress 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Progress 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Progress 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Progress 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Progress 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Progress 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Progress 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Progress 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Progress 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Progress 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Progress 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Progress 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Progress 
```

### `maximum(_:)`

``` swift
public func maximum(_ value: String) -> Progress 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> Progress 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> Progress 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Progress 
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
