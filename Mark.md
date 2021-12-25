# Mark

The element represents a run of text in the document marked or highlighted for reference purposes.

``` swift
public struct Mark: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-mark-element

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
public func accessKey(_ value: String) -> Mark 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Mark 
```

### `autofocus()`

``` swift
public func autofocus() -> Mark 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Mark 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Mark 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Mark 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Mark 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Mark 
```

### `hidden()`

``` swift
public func hidden() -> Mark 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Mark 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Mark 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Mark 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Mark 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Mark 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Mark 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Mark 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Mark 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Mark 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Mark 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Mark 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Mark 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Mark 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Mark 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Mark 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Mark 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Mark 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Mark 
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
