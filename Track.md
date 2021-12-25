# Track

The element allows to specify explicit external timed text tracks for media elements.

``` swift
public struct Track: EmptyNode, MediaElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-track-element

## Inheritance

[`DefaultAttribute`](./DefaultAttribute), [`KindAttribute`](./KindAttribute), [`LabelAttribute`](./LabelAttribute), [`AnyContent`](./AnyContent), [`EmptyNode`](./EmptyNode), `GlobalAttributes`, [`SourceAttribute`](./SourceAttribute), [`MediaElement`](./MediaElement), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Track 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Track 
```

### `autofocus()`

``` swift
public func autofocus() -> Track 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Track 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Track 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Track 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Track 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Track 
```

### `hidden()`

``` swift
public func hidden() -> Track 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Track 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Track 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Track 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Track 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Track 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Track 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Track 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Track 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Track 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Track 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Track 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Track 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Track 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Track 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Track 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Track 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Track 
```

### `kind(_:)`

``` swift
public func kind(_ value: String) -> Track 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Track 
```

### `label(_:)`

``` swift
public func label(_ value: String) -> Track 
```

### `` `default`() ``

``` swift
public func `default`() -> Track 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Track 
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
