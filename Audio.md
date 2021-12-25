# Audio

The element represents a comment output.

``` swift
public struct Audio: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-audio-element

## Inheritance

[`AutoplayAttribute`](./AutoplayAttribute), [`ControlsAttribute`](./ControlsAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`LoopAttribute`](./LoopAttribute), [`MutedAttribute`](./MutedAttribute), [`SourceAttribute`](./SourceAttribute), [`BodyElement`](./BodyElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<MediaElement> content: () -> [MediaElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Audio 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Audio 
```

### `autofocus()`

``` swift
public func autofocus() -> Audio 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Audio 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Audio 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Audio 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Audio 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Audio 
```

### `hidden()`

``` swift
public func hidden() -> Audio 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Audio 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Audio 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Audio 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Audio 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Audio 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Audio 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Audio 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Audio 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Audio 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Audio 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Audio 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Audio 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Audio 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Audio 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Audio 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Audio 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Audio 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Audio 
```

### `autoplay()`

``` swift
public func autoplay() -> Audio 
```

### `loop()`

``` swift
public func loop() -> Audio 
```

### `muted()`

``` swift
public func muted() -> Audio 
```

### `controls()`

``` swift
public func controls() -> Audio 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Audio 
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
