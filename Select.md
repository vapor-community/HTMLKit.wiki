# Select

The element represents a control for selecting amongst a set of options.

``` swift
public struct Select: ContentNode, FormElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-select-element

## Inheritance

[`AutocompleteAttribute`](./AutocompleteAttribute), [`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`MultipleAttribute`](./MultipleAttribute), [`NameAttribute`](./NameAttribute), [`RequiredAttribute`](./RequiredAttribute), [`AnyContent`](./AnyContent), [`FormElement`](./FormElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`SizeAttribute`](./SizeAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Select 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Select 
```

### `autofocus()`

``` swift
public func autofocus() -> Select 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Select 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Select 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Select 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Select 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Select 
```

### `hidden()`

``` swift
public func hidden() -> Select 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Select 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Select 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Select 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Select 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Select 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Select 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Select 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Select 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Select 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Select 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Select 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Select 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Select 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Select 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Select 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Select 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Select 
```

### `hasCompletion(_:)`

``` swift
public func hasCompletion(_ condition: Bool) -> Select 
```

### `disabled()`

``` swift
public func disabled() -> Select 
```

### `form(_:)`

``` swift
public func form(_ value: String) -> Select 
```

### `multiple()`

``` swift
public func multiple() -> Select 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Select 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Select 
```

### `required()`

``` swift
public func required() -> Select 
```

### `size(_:)`

``` swift
public func size(_ size: Int) -> Select 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Select 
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
