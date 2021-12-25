# DeletedText

The element represents a removal from the document.

``` swift
public struct DeletedText: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-del-element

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
public func accessKey(_ value: String) -> DeletedText 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> DeletedText 
```

### `autofocus()`

``` swift
public func autofocus() -> DeletedText 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> DeletedText 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> DeletedText 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> DeletedText 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> DeletedText 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> DeletedText 
```

### `hidden()`

``` swift
public func hidden() -> DeletedText 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> DeletedText 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> DeletedText 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> DeletedText 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> DeletedText 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> DeletedText 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> DeletedText 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> DeletedText 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> DeletedText 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> DeletedText 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> DeletedText 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> DeletedText 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> DeletedText 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> DeletedText 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> DeletedText 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> DeletedText 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> DeletedText 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> DeletedText 
```

### `cite(_:)`

``` swift
public func cite(_ value: String) -> DeletedText 
```

### `dateTime(_:)`

``` swift
public func dateTime(_ value: String) -> DeletedText 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> DeletedText 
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
