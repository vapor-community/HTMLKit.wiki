# Map

The element represents a comment output.

``` swift
public struct Map: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-map-elements

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), `GlobalAttributes`, [`NameAttribute`](./NameAttribute), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<MapElement> content: () -> [MapElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Map 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Map 
```

### `autofocus()`

``` swift
public func autofocus() -> Map 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Map 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Map 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Map 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Map 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Map 
```

### `hidden()`

``` swift
public func hidden() -> Map 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Map 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Map 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Map 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Map 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Map 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Map 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Map 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Map 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Map 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Map 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Map 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Map 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Map 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Map 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Map 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Map 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Map 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Map 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Map 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Map 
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
