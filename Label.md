# Label

The element represents a caption for a form control.

``` swift
public struct Label: ContentNode, FormElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-label-element

## Inheritance

[`ForAttribute`](./ForAttribute), [`AnyContent`](./AnyContent), [`FormElement`](./FormElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable), [`Localizable`](./Localizable)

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
public func accessKey(_ value: String) -> Label 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Label 
```

### `autofocus()`

``` swift
public func autofocus() -> Label 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Label 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Label 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Label 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Label 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Label 
```

### `hidden()`

``` swift
public func hidden() -> Label 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Label 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Label 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Label 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Label 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Label 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Label 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Label 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Label 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Label 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Label 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Label 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Label 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Label 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Label 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Label 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Label 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Label 
```

### `` `for`(_:) ``

``` swift
public func `for`(_ value: String) -> Label 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Label 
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
