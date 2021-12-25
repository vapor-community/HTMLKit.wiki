# Picture

The element is a container which provides multiple sources to its contained image element.

``` swift
public struct Picture: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-picture-element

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
public func accessKey(_ value: String) -> Picture 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Picture 
```

### `autofocus()`

``` swift
public func autofocus() -> Picture 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Picture 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Picture 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Picture 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Picture 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Picture 
```

### `hidden()`

``` swift
public func hidden() -> Picture 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Picture 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Picture 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Picture 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Picture 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Picture 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Picture 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Picture 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Picture 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Picture 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Picture 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Picture 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Picture 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Picture 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Picture 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Picture 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Picture 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Picture 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Picture 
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
