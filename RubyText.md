# RubyText

The element marks the ruby text component of a ruby annotation.

``` swift
public struct RubyText: ContentNode, RubyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-rt-element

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
public func accessKey(_ value: String) -> RubyText 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> RubyText 
```

### `autofocus()`

``` swift
public func autofocus() -> RubyText 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> RubyText 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> RubyText 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> RubyText 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> RubyText 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> RubyText 
```

### `hidden()`

``` swift
public func hidden() -> RubyText 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> RubyText 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> RubyText 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> RubyText 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> RubyText 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> RubyText 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> RubyText 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> RubyText 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> RubyText 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> RubyText 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> RubyText 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> RubyText 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> RubyText 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> RubyText 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> RubyText 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> RubyText 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> RubyText 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> RubyText 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> RubyText 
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
