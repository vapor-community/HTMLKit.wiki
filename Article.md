# Article

The element represents a self-contained content.

``` swift
public struct Article: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-article-element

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
public func accessKey(_ value: String) -> Article 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Article 
```

### `autofocus()`

``` swift
public func autofocus() -> Article 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Article 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Article 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Article 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Article 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Article 
```

### `hidden()`

``` swift
public func hidden() -> Article 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Article 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Article 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Article 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Article 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Article 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Article 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Article 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Article 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Article 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Article 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Article 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Article 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Article 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Article 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Article 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Article 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Article 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Article 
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
