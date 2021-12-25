# Input

The element represents a typed data field to allow the user to edit the data.

``` swift
public struct Input: EmptyNode, FormElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-input-element

## Inheritance

[`AcceptAttribute`](./AcceptAttribute), [`AlternateAttribute`](./AlternateAttribute), [`AutocompleteAttribute`](./AutocompleteAttribute), [`CheckedAttribute`](./CheckedAttribute), [`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`FormActionAttribute`](./FormActionAttribute), [`HeightAttribute`](./HeightAttribute), [`ListAttribute`](./ListAttribute), [`MaximumValueAttribute`](./MaximumValueAttribute), [`MaximumLengthAttribute`](./MaximumLengthAttribute), [`MinimumValueAttribute`](./MinimumValueAttribute), [`MinimumLengthAttribute`](./MinimumLengthAttribute), [`PatternAttribute`](./PatternAttribute), [`PlaceholderAttribute`](./PlaceholderAttribute), [`SizeAttribute`](./SizeAttribute), [`SourceAttribute`](./SourceAttribute), [`StepAttribute`](./StepAttribute), [`ValueAttribute`](./ValueAttribute), [`WidthAttribute`](./WidthAttribute), [`InvalidEventAttribute`](./InvalidEventAttribute), [`AnyContent`](./AnyContent), [`FormElement`](./FormElement), [`EmptyNode`](./EmptyNode), `GlobalAttributes`, [`MultipleAttribute`](./MultipleAttribute), [`NameAttribute`](./NameAttribute), [`ReadyOnlyAttribute`](./ReadyOnlyAttribute), [`RequiredAttribute`](./RequiredAttribute), [`TypeAttribute`](./TypeAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `onInvalid(_:)`

``` swift
public func onInvalid(_ value: String) -> Input 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Input 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Input 
```

### `autofocus()`

``` swift
public func autofocus() -> Input 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Input 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Input 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Input 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Input 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Input 
```

### `hidden()`

``` swift
public func hidden() -> Input 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Input 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Input 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Input 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Input 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Input 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Input 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Input 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Input 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Input 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Input 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Input 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Input 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Input 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Input 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Input 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Input 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Input 
```

### `accept(_:)`

``` swift
public func accept(_ value: String) -> Input 
```

### `alternate(_:)`

``` swift
public func alternate(_ value: String) -> Input 
```

### `hasCompletion(_:)`

``` swift
public func hasCompletion(_ condition: Bool) -> Input 
```

### `checked()`

``` swift
public func checked() -> Input 
```

### `disabled()`

``` swift
public func disabled() -> Input 
```

### `form(_:)`

``` swift
public func form(_ value: String) -> Input 
```

### `formAction(_:)`

``` swift
public func formAction(_ value: String) -> Input 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Input 
```

### `list(_:)`

``` swift
public func list(_ value: String) -> Input 
```

### `maximum(_:)`

``` swift
public func maximum(_ value: String) -> Input 
```

### `maximum(length:)`

``` swift
public func maximum(length value: String) -> Input 
```

### `minimum(_:)`

``` swift
public func minimum(_ value: String) -> Input 
```

### `minimum(length:)`

``` swift
public func minimum(length value: String) -> Input 
```

### `multiple()`

``` swift
public func multiple() -> Input 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Input 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Input 
```

### `pattern(_:)`

``` swift
public func pattern(_ regex: String) -> Input 
```

### `placeholder(_:)`

``` swift
public func placeholder(_ value: String) -> Input 
```

### `placeholder(_:)`

``` swift
public func placeholder(_ value: TemplateValue<String>) -> Input 
```

### `readonly()`

``` swift
public func readonly() -> Input 
```

### `required()`

``` swift
public func required() -> Input 
```

### `size(_:)`

``` swift
public func size(_ size: Int) -> Input 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Input 
```

### `step(_:)`

``` swift
public func step(_ size: Int) -> Input 
```

### `type(_:)`

``` swift
public func type(_ value: Inputs) -> Input 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> Input 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> Input 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Input 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Input 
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
