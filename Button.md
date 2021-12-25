# Button

The element represents a comment output.

``` swift
public struct Button: ContentNode, FormElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-button-element

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`FormActionAttribute`](./FormActionAttribute), [`TypeAttribute`](./TypeAttribute), [`AnyContent`](./AnyContent), [`FormElement`](./FormElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`NameAttribute`](./NameAttribute), [`ValueAttribute`](./ValueAttribute), [`Modifiable`](./Modifiable), [`Localizable`](./Localizable)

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
public func accessKey(_ value: String) -> Button 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Button 
```

### `autofocus()`

``` swift
public func autofocus() -> Button 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Button 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Button 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Button 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Button 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Button 
```

### `hidden()`

``` swift
public func hidden() -> Button 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Button 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Button 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Button 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Button 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Button 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Button 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Button 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Button 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Button 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Button 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Button 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Button 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Button 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Button 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Button 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Button 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Button 
```

### `disabled()`

``` swift
public func disabled() -> Button 
```

### `form(_:)`

``` swift
public func form(_ value: String) -> Button 
```

### `formAction(_:)`

``` swift
public func formAction(_ value: String) -> Button 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Button 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Button 
```

### `type(_:)`

``` swift
public func type(_ value: Buttons) -> Button 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> Button 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> Button 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Button 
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
