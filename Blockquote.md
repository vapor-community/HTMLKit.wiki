# Blockquote

The element represents a section that is quoted from another source.

``` swift
public struct Blockquote: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-blockquote-element

## Inheritance

[`CiteAttribute`](./CiteAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable), [`Localizable`](./Localizable)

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
public func accessKey(_ value: String) -> Blockquote 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Blockquote 
```

### `autofocus()`

``` swift
public func autofocus() -> Blockquote 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Blockquote 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Blockquote 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Blockquote 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Blockquote 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Blockquote 
```

### `hidden()`

``` swift
public func hidden() -> Blockquote 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Blockquote 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Blockquote 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Blockquote 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Blockquote 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Blockquote 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Blockquote 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Blockquote 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Blockquote 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Blockquote 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Blockquote 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Blockquote 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Blockquote 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Blockquote 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Blockquote 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Blockquote 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Blockquote 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Blockquote 
```

### `cite(_:)`

``` swift
public func cite(_ value: String) -> Blockquote 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Blockquote 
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
