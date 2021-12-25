# Fieldset

The element represents a set of form controls grouped together.

``` swift
public struct Fieldset: ContentNode, FormElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-fieldset-element

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`AnyContent`](./AnyContent), [`FormElement`](./FormElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`NameAttribute`](./NameAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Fieldset 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Fieldset 
```

### `autofocus()`

``` swift
public func autofocus() -> Fieldset 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Fieldset 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Fieldset 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Fieldset 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Fieldset 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Fieldset 
```

### `hidden()`

``` swift
public func hidden() -> Fieldset 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Fieldset 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Fieldset 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Fieldset 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Fieldset 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Fieldset 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Fieldset 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Fieldset 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Fieldset 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Fieldset 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Fieldset 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Fieldset 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Fieldset 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Fieldset 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Fieldset 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Fieldset 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Fieldset 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Fieldset 
```

### `disabled()`

``` swift
public func disabled() -> Fieldset 
```

### `form(_:)`

``` swift
public func form(_ value: String) -> Fieldset 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Fieldset 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Fieldset 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Fieldset 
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
