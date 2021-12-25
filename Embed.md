# Embed

The element provides an integration point for an external application or interactive content.

``` swift
public struct Embed: EmptyNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-embed-element

## Inheritance

`GlobalAttributes`, [`HeightAttribute`](./HeightAttribute), [`SourceAttribute`](./SourceAttribute), [`TypeAttribute`](./TypeAttribute), [`WidthAttribute`](./WidthAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`EmptyNode`](./EmptyNode), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Embed 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Embed 
```

### `autofocus()`

``` swift
public func autofocus() -> Embed 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Embed 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Embed 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Embed 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Embed 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Embed 
```

### `hidden()`

``` swift
public func hidden() -> Embed 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Embed 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Embed 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Embed 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Embed 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Embed 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Embed 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Embed 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Embed 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Embed 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Embed 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Embed 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Embed 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Embed 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Embed 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Embed 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Embed 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Embed 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Embed 
```

### `type(_:)`

``` swift
public func type(_ value: MediaType) -> Embed 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Embed 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Embed 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Embed 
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
