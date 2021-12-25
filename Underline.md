# Underline

The element specifies that the enclosed text should be displayed as underlined.

``` swift
public struct Underline: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-u-element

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
public func accessKey(_ value: String) -> Underline 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Underline 
```

### `autofocus()`

``` swift
public func autofocus() -> Underline 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Underline 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Underline 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Underline 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Underline 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Underline 
```

### `hidden()`

``` swift
public func hidden() -> Underline 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Underline 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Underline 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Underline 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Underline 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Underline 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Underline 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Underline 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Underline 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Underline 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Underline 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Underline 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Underline 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Underline 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Underline 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Underline 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Underline 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Underline 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Underline 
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
