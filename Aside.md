# Aside

The element defines some content aside from the content it is placed in.

``` swift
public struct Aside: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-aside-element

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
public func accessKey(_ value: String) -> Aside 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Aside 
```

### `autofocus()`

``` swift
public func autofocus() -> Aside 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Aside 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Aside 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Aside 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Aside 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Aside 
```

### `hidden()`

``` swift
public func hidden() -> Aside 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Aside 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Aside 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Aside 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Aside 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Aside 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Aside 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Aside 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Aside 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Aside 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Aside 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Aside 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Aside 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Aside 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Aside 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Aside 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Aside 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Aside 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Aside 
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
