# Meta

The element provides meta information about the document.

``` swift
public struct Meta: EmptyNode, HeadElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-meta-element

## Inheritance

[`CharsetAttribute`](./CharsetAttribute), [`ContentAttribute`](./ContentAttribute), [`EquivalentAttribute`](./EquivalentAttribute), [`AnyContent`](./AnyContent), `GlobalAttributes`, [`NameAttribute`](./NameAttribute), [`PropertyAttribute`](./PropertyAttribute), [`HeadElement`](./HeadElement), [`EmptyNode`](./EmptyNode), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Meta 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Meta 
```

### `autofocus()`

``` swift
public func autofocus() -> Meta 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Meta 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Meta 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Meta 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Meta 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Meta 
```

### `hidden()`

``` swift
public func hidden() -> Meta 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Meta 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Meta 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Meta 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Meta 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Meta 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Meta 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Meta 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Meta 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Meta 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Meta 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Meta 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Meta 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Meta 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Meta 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Meta 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Meta 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Meta 
```

### `content(_:)`

``` swift
public func content(_ value: String) -> Meta 
```

### `content(_:)`

``` swift
public func content(_ value: TemplateValue<String>) -> Meta 
```

### `name(_:)`

``` swift
public func name(_ value: NameType) -> Meta 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<NameType>) -> Meta 
```

### `property(_:)`

``` swift
public func property(_ type: Graphs) -> Meta 
```

### `charset(_:)`

``` swift
public func charset(_ value: Charset) -> Meta 
```

### `equivalent(_:)`

``` swift
public func equivalent(_ value: Equivalent) -> Meta 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Meta 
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
