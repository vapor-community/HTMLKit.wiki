# InsertedText

The element represents an addition to the document.

``` swift
public struct InsertedText: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-ins-element

## Inheritance

[`CiteAttribute`](./CiteAttribute), [`DateTimeAttribute`](./DateTimeAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> InsertedText 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> InsertedText 
```

### `autofocus()`

``` swift
public func autofocus() -> InsertedText 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> InsertedText 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> InsertedText 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> InsertedText 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> InsertedText 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> InsertedText 
```

### `hidden()`

``` swift
public func hidden() -> InsertedText 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> InsertedText 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> InsertedText 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> InsertedText 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> InsertedText 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> InsertedText 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> InsertedText 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> InsertedText 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> InsertedText 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> InsertedText 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> InsertedText 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> InsertedText 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> InsertedText 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> InsertedText 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> InsertedText 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> InsertedText 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> InsertedText 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> InsertedText 
```

### `cite(_:)`

``` swift
public func cite(_ value: String) -> InsertedText 
```

### `dateTime(_:)`

``` swift
public func dateTime(_ value: String) -> InsertedText 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> InsertedText 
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
