# Style

The element contains style information for the document.

``` swift
public struct Style: ContentNode, HeadElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-style-element

## Inheritance

[`AnyContent`](./AnyContent), `GlobalAttributes`, [`MediaAttribute`](./MediaAttribute), [`TypeAttribute`](./TypeAttribute), [`LoadEventAttribute`](./LoadEventAttribute), [`HeadElement`](./HeadElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `onLoad(_:)`

``` swift
public func onLoad(_ value: String) -> Style 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Style 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Style 
```

### `autofocus()`

``` swift
public func autofocus() -> Style 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Style 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Style 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Style 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Style 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Style 
```

### `hidden()`

``` swift
public func hidden() -> Style 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Style 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Style 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Style 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Style 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Style 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Style 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Style 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Style 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Style 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Style 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Style 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Style 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Style 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Style 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Style 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Style 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Style 
```

### `type(_:)`

``` swift
public func type(_ value: MediaType) -> Style 
```

### `media(_:)`

``` swift
public func media(_ value: String) -> Style 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Style 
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
