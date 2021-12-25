# Summary

The element represents a summary, caption, or legend for the rest of the content.

``` swift
public struct Summary: ContentNode, InputElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-summary-element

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
public func accessKey(_ value: String) -> Summary 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Summary 
```

### `autofocus()`

``` swift
public func autofocus() -> Summary 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Summary 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Summary 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Summary 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Summary 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Summary 
```

### `hidden()`

``` swift
public func hidden() -> Summary 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Summary 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Summary 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Summary 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Summary 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Summary 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Summary 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Summary 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Summary 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Summary 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Summary 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Summary 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Summary 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Summary 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Summary 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Summary 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Summary 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Summary 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Summary 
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
