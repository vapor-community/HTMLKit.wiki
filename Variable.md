# Variable

The element indicates a variable name.

``` swift
public struct Variable: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-link-element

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
public func accessKey(_ value: String) -> Variable 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Variable 
```

### `autofocus()`

``` swift
public func autofocus() -> Variable 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Variable 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Variable 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Variable 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Variable 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Variable 
```

### `hidden()`

``` swift
public func hidden() -> Variable 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Variable 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Variable 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Variable 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Variable 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Variable 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Variable 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Variable 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Variable 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Variable 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Variable 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Variable 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Variable 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Variable 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Variable 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Variable 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Variable 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Variable 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Variable 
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
