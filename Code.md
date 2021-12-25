# Code

The element represents an example of code.

``` swift
public struct Code: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-code-element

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
public func accessKey(_ value: String) -> Code 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Code 
```

### `autofocus()`

``` swift
public func autofocus() -> Code 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Code 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Code 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Code 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Code 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Code 
```

### `hidden()`

``` swift
public func hidden() -> Code 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Code 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Code 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Code 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Code 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Code 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Code 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Code 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Code 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Code 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Code 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Code 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Code 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Code 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Code 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Code 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Code 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Code 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Code 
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
