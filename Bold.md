# Bold

The element represents an bold font text.

``` swift
public struct Bold: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-b-element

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
public func accessKey(_ value: String) -> Bold 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Bold 
```

### `autofocus()`

``` swift
public func autofocus() -> Bold 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Bold 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Bold 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Bold 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Bold 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Bold 
```

### `hidden()`

``` swift
public func hidden() -> Bold 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Bold 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Bold 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Bold 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Bold 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Bold 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Bold 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Bold 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Bold 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Bold 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Bold 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Bold 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Bold 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Bold 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Bold 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Bold 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Bold 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Bold 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Bold 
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
