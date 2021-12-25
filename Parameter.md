# Parameter

The element defines parameters for plugins invoked by an object element.

``` swift
public struct Parameter: EmptyNode, ObjectElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-param-element

## Inheritance

`GlobalAttributes`, [`NameAttribute`](./NameAttribute), [`ValueAttribute`](./ValueAttribute), [`AnyContent`](./AnyContent), [`ObjectElement`](./ObjectElement), [`EmptyNode`](./EmptyNode), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Parameter 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Parameter 
```

### `autofocus()`

``` swift
public func autofocus() -> Parameter 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Parameter 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Parameter 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Parameter 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Parameter 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Parameter 
```

### `hidden()`

``` swift
public func hidden() -> Parameter 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Parameter 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Parameter 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Parameter 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Parameter 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Parameter 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Parameter 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Parameter 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Parameter 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Parameter 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Parameter 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Parameter 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Parameter 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Parameter 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Parameter 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Parameter 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Parameter 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Parameter 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Parameter 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Parameter 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> Parameter 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> Parameter 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Parameter 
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
