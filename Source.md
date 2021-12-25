# Source

The element allows authors to specify multiple alternative source for other elements.

``` swift
public struct Source: EmptyNode, MediaElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-source-element

## Inheritance

[`HeightAttribute`](./HeightAttribute), [`SourceAttribute`](./SourceAttribute), [`AnyContent`](./AnyContent), [`EmptyNode`](./EmptyNode), `GlobalAttributes`, [`MediaAttribute`](./MediaAttribute), [`SizesAttribute`](./SizesAttribute), [`TypeAttribute`](./TypeAttribute), [`WidthAttribute`](./WidthAttribute), [`MediaElement`](./MediaElement), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Source 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Source 
```

### `autofocus()`

``` swift
public func autofocus() -> Source 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Source 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Source 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Source 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Source 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Source 
```

### `hidden()`

``` swift
public func hidden() -> Source 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Source 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Source 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Source 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Source 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Source 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Source 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Source 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Source 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Source 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Source 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Source 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Source 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Source 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Source 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Source 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Source 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Source 
```

### `type(_:)`

``` swift
public func type(_ value: MediaType) -> Source 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Source 
```

### `sizes(_:)`

``` swift
public func sizes(_ size: Int) -> Source 
```

### `media(_:)`

``` swift
public func media(_ value: String) -> Source 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Source 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Source 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Source 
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
