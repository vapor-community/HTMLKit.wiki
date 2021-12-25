# Title

The element represents the document's title.

``` swift
public struct Title: ContentNode, HeadElement 
```

## Description

There must be no more than one title element per document.

## References

https://html.spec.whatwg.org/\#the-title-element

## Inheritance

[`AnyContent`](./AnyContent), `GlobalAttributes`, [`HeadElement`](./HeadElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<String> content: () -> [String]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Title 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Title 
```

### `autofocus()`

``` swift
public func autofocus() -> Title 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Title 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Title 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Title 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Title 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Title 
```

### `hidden()`

``` swift
public func hidden() -> Title 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Title 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Title 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Title 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Title 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Title 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Title 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Title 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Title 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Title 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Title 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Title 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Title 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Title 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Title 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Title 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Title 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Title 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Title 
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
