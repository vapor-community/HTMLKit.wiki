# HeadingGroup

The element is used to group a set of heading elements.

``` swift
public struct HeadingGroup: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-hgroup-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> HeadingGroup 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> HeadingGroup 
```

### `autofocus()`

``` swift
public func autofocus() -> HeadingGroup 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> HeadingGroup 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> HeadingGroup 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> HeadingGroup 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> HeadingGroup 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> HeadingGroup 
```

### `hidden()`

``` swift
public func hidden() -> HeadingGroup 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> HeadingGroup 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> HeadingGroup 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> HeadingGroup 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> HeadingGroup 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> HeadingGroup 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> HeadingGroup 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> HeadingGroup 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> HeadingGroup 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> HeadingGroup 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> HeadingGroup 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> HeadingGroup 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> HeadingGroup 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> HeadingGroup 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> HeadingGroup 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> HeadingGroup 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> HeadingGroup 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> HeadingGroup 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> HeadingGroup 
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
