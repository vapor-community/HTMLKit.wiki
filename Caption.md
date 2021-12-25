# Caption

The element represents the title of the table.

``` swift
public struct Caption: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-caption-element

## Inheritance

[`AnyContent`](./AnyContent), [`TableElement`](./TableElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Caption 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Caption 
```

### `autofocus()`

``` swift
public func autofocus() -> Caption 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Caption 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Caption 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Caption 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Caption 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Caption 
```

### `hidden()`

``` swift
public func hidden() -> Caption 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Caption 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Caption 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Caption 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Caption 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Caption 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Caption 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Caption 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Caption 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Caption 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Caption 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Caption 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Caption 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Caption 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Caption 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Caption 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Caption 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Caption 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Caption 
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
