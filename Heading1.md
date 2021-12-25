# Heading1

The element represents a heading.

``` swift
public struct Heading1: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements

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
public func accessKey(_ value: String) -> Heading1 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Heading1 
```

### `autofocus()`

``` swift
public func autofocus() -> Heading1 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Heading1 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Heading1 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Heading1 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Heading1 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Heading1 
```

### `hidden()`

``` swift
public func hidden() -> Heading1 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Heading1 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Heading1 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Heading1 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Heading1 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Heading1 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Heading1 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Heading1 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Heading1 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Heading1 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Heading1 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Heading1 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Heading1 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Heading1 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Heading1 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Heading1 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Heading1 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Heading1 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Heading1 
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
