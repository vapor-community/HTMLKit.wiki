# OptionGroup

The element represents a group of options.

``` swift
public struct OptionGroup: ContentNode, InputElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-optgroup-element

## Inheritance

[`DisabledAttribute`](./DisabledAttribute), [`LabelAttribute`](./LabelAttribute), [`AnyContent`](./AnyContent), `GlobalAttributes`, [`InputElement`](./InputElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> OptionGroup 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> OptionGroup 
```

### `autofocus()`

``` swift
public func autofocus() -> OptionGroup 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> OptionGroup 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> OptionGroup 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> OptionGroup 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> OptionGroup 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> OptionGroup 
```

### `hidden()`

``` swift
public func hidden() -> OptionGroup 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> OptionGroup 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> OptionGroup 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> OptionGroup 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> OptionGroup 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> OptionGroup 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> OptionGroup 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> OptionGroup 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> OptionGroup 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> OptionGroup 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> OptionGroup 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> OptionGroup 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> OptionGroup 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> OptionGroup 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> OptionGroup 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> OptionGroup 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> OptionGroup 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> OptionGroup 
```

### `disabled()`

``` swift
public func disabled() -> OptionGroup 
```

### `label(_:)`

``` swift
public func label(_ value: String) -> OptionGroup 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> OptionGroup 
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
