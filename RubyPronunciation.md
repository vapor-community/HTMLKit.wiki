# RubyPronunciation

The element represents nothing.

``` swift
public struct RubyPronunciation: ContentNode, RubyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-rp-element

## Inheritance

[`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`RubyElement`](./RubyElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> RubyPronunciation 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> RubyPronunciation 
```

### `autofocus()`

``` swift
public func autofocus() -> RubyPronunciation 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> RubyPronunciation 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> RubyPronunciation 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> RubyPronunciation 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> RubyPronunciation 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> RubyPronunciation 
```

### `hidden()`

``` swift
public func hidden() -> RubyPronunciation 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> RubyPronunciation 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> RubyPronunciation 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> RubyPronunciation 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> RubyPronunciation 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> RubyPronunciation 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> RubyPronunciation 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> RubyPronunciation 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> RubyPronunciation 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> RubyPronunciation 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> RubyPronunciation 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> RubyPronunciation 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> RubyPronunciation 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> RubyPronunciation 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> RubyPronunciation 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> RubyPronunciation 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> RubyPronunciation 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> RubyPronunciation 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> RubyPronunciation 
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
