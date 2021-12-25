# KeyboardInput

The element represents user input.

``` swift
public struct KeyboardInput: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-kbd-element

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
public func accessKey(_ value: String) -> KeyboardInput 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> KeyboardInput 
```

### `autofocus()`

``` swift
public func autofocus() -> KeyboardInput 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> KeyboardInput 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> KeyboardInput 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> KeyboardInput 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> KeyboardInput 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> KeyboardInput 
```

### `hidden()`

``` swift
public func hidden() -> KeyboardInput 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> KeyboardInput 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> KeyboardInput 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> KeyboardInput 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> KeyboardInput 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> KeyboardInput 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> KeyboardInput 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> KeyboardInput 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> KeyboardInput 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> KeyboardInput 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> KeyboardInput 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> KeyboardInput 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> KeyboardInput 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> KeyboardInput 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> KeyboardInput 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> KeyboardInput 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> KeyboardInput 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> KeyboardInput 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> KeyboardInput 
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
