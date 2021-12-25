# Italic

The element represents an italic font text.

``` swift
public struct Italic: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-i-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable), [`Localizable`](./Localizable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Italic 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Italic 
```

### `autofocus()`

``` swift
public func autofocus() -> Italic 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Italic 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Italic 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Italic 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Italic 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Italic 
```

### `hidden()`

``` swift
public func hidden() -> Italic 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Italic 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Italic 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Italic 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Italic 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Italic 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Italic 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Italic 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Italic 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Italic 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Italic 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Italic 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Italic 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Italic 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Italic 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Italic 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Italic 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Italic 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Italic 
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
