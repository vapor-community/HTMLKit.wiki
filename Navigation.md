# Navigation

The element represents a section of a page that links to other pages or parts within the page.

``` swift
public struct Navigation: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-nav-element)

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
public func accessKey(_ value: String) -> Navigation 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Navigation 
```

### `autofocus()`

``` swift
public func autofocus() -> Navigation 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Navigation 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Navigation 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Navigation 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Navigation 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Navigation 
```

### `hidden()`

``` swift
public func hidden() -> Navigation 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Navigation 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Navigation 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Navigation 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Navigation 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Navigation 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Navigation 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Navigation 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Navigation 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Navigation 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Navigation 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Navigation 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Navigation 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Navigation 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Navigation 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Navigation 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Navigation 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Navigation 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Navigation 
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
