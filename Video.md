# Video

The element represents a comment output.

``` swift
public struct Video: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-video-element

## Inheritance

[`AutoplayAttribute`](./AutoplayAttribute), [`ControlsAttribute`](./ControlsAttribute), [`HeightAttribute`](./HeightAttribute), [`LoopAttribute`](./LoopAttribute), [`MutedAttribute`](./MutedAttribute), [`SourceAttribute`](./SourceAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`WidthAttribute`](./WidthAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<MediaElement> content: () -> [MediaElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Video 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Video 
```

### `autofocus()`

``` swift
public func autofocus() -> Video 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Video 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Video 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Video 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Video 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Video 
```

### `hidden()`

``` swift
public func hidden() -> Video 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Video 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Video 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Video 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Video 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Video 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Video 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Video 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Video 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Video 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Video 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Video 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Video 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Video 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Video 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Video 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Video 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Video 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Video 
```

### `autoplay()`

``` swift
public func autoplay() -> Video 
```

### `loop()`

``` swift
public func loop() -> Video 
```

### `muted()`

``` swift
public func muted() -> Video 
```

### `controls()`

``` swift
public func controls() -> Video 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Video 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Video 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Video 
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
