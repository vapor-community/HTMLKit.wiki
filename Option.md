# Option

The element represents an option.

``` swift
public struct Option: ContentNode, InputElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-option-element

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`LabelAttribute`](./LabelAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`ValueAttribute`](./ValueAttribute), [`InputElement`](./InputElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<String> content: () -> [String]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Option 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Option 
```

### `autofocus()`

``` swift
public func autofocus() -> Option 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Option 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Option 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Option 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Option 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Option 
```

### `hidden()`

``` swift
public func hidden() -> Option 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Option 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Option 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Option 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Option 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Option 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Option 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Option 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Option 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Option 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Option 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Option 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Option 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Option 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Option 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Option 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Option 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Option 
```

### `disabled()`

``` swift
public func disabled() -> Option 
```

### `label(_:)`

``` swift
public func label(_ value: String) -> Option 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> Option 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> Option 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Option 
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
