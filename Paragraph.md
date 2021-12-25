# Paragraph

The element is used to define a paragraph.

``` swift
public struct Paragraph: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-p-element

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
public func accessKey(_ value: String) -> Paragraph 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Paragraph 
```

### `autofocus()`

``` swift
public func autofocus() -> Paragraph 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Paragraph 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Paragraph 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Paragraph 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Paragraph 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Paragraph 
```

### `hidden()`

``` swift
public func hidden() -> Paragraph 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Paragraph 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Paragraph 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Paragraph 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Paragraph 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Paragraph 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Paragraph 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Paragraph 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Paragraph 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Paragraph 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Paragraph 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Paragraph 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Paragraph 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Paragraph 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Paragraph 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Paragraph 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Paragraph 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Paragraph 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Paragraph 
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
