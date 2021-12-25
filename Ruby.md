# Ruby

The element allows one or more spans of phrasing content to be marked with ruby annotations.

``` swift
public struct Ruby: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-ruby-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<RubyElement> content: () -> [RubyElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Ruby 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Ruby 
```

### `autofocus()`

``` swift
public func autofocus() -> Ruby 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Ruby 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Ruby 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Ruby 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Ruby 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Ruby 
```

### `hidden()`

``` swift
public func hidden() -> Ruby 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Ruby 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Ruby 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Ruby 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Ruby 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Ruby 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Ruby 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Ruby 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Ruby 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Ruby 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Ruby 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Ruby 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Ruby 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Ruby 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Ruby 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Ruby 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Ruby 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Ruby 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Ruby 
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
