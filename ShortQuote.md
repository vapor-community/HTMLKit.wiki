# ShortQuote

The element is used for a short quotation.

``` swift
public struct ShortQuote: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-q-element

## Inheritance

[`CiteAttribute`](./CiteAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> ShortQuote 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> ShortQuote 
```

### `autofocus()`

``` swift
public func autofocus() -> ShortQuote 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> ShortQuote 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> ShortQuote 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> ShortQuote 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> ShortQuote 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> ShortQuote 
```

### `hidden()`

``` swift
public func hidden() -> ShortQuote 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> ShortQuote 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> ShortQuote 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> ShortQuote 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> ShortQuote 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> ShortQuote 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> ShortQuote 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> ShortQuote 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> ShortQuote 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> ShortQuote 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> ShortQuote 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> ShortQuote 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> ShortQuote 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> ShortQuote 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> ShortQuote 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> ShortQuote 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> ShortQuote 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> ShortQuote 
```

### `cite(_:)`

``` swift
public func cite(_ value: String) -> ShortQuote 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> ShortQuote 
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
