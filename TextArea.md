# TextArea

The element represents a multiline plain text edit control.

``` swift
public struct TextArea: ContentNode, FormElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-textarea-element

## Inheritance

[`AutocompleteAttribute`](./AutocompleteAttribute), [`ColumnsAttribute`](./ColumnsAttribute), [`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`AnyContent`](./AnyContent), `GlobalAttributes`, [`MaximumLengthAttribute`](./MaximumLengthAttribute), [`MinimumLengthAttribute`](./MinimumLengthAttribute), [`NameAttribute`](./NameAttribute), [`PlaceholderAttribute`](./PlaceholderAttribute), [`ReadyOnlyAttribute`](./ReadyOnlyAttribute), [`RequiredAttribute`](./RequiredAttribute), [`RowsAttribute`](./RowsAttribute), [`WrapAttribute`](./WrapAttribute), [`FormElement`](./FormElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<String> content: () -> [String]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> TextArea 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> TextArea 
```

### `autofocus()`

``` swift
public func autofocus() -> TextArea 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> TextArea 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> TextArea 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> TextArea 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> TextArea 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> TextArea 
```

### `hidden()`

``` swift
public func hidden() -> TextArea 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> TextArea 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> TextArea 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> TextArea 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> TextArea 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> TextArea 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> TextArea 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> TextArea 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> TextArea 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> TextArea 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> TextArea 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> TextArea 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> TextArea 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> TextArea 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> TextArea 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> TextArea 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> TextArea 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> TextArea 
```

### `hasCompletion(_:)`

``` swift
public func hasCompletion(_ condition: Bool) -> TextArea 
```

### `columns(_:)`

``` swift
public func columns(_ size: Int) -> TextArea 
```

### `disabled()`

``` swift
public func disabled() -> TextArea 
```

### `form(_:)`

``` swift
public func form(_ value: String) -> TextArea 
```

### `maximum(length:)`

``` swift
public func maximum(length value: String) -> TextArea 
```

### `minimum(length:)`

``` swift
public func minimum(length value: String) -> TextArea 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> TextArea 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> TextArea 
```

### `placeholder(_:)`

``` swift
public func placeholder(_ value: String) -> TextArea 
```

### `placeholder(_:)`

``` swift
public func placeholder(_ value: TemplateValue<String>) -> TextArea 
```

### `readonly()`

``` swift
public func readonly() -> TextArea 
```

### `required()`

``` swift
public func required() -> TextArea 
```

### `rows(_:)`

``` swift
public func rows(_ size: Int) -> TextArea 
```

### `wrap(_:)`

``` swift
public func wrap(_ type: Wrapping) -> TextArea 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> TextArea 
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
