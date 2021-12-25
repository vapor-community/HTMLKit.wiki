# SampleOutput

The element represents sample or quoted output from another program or computing system.

``` swift
public struct SampleOutput: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-samp-element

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
public func accessKey(_ value: String) -> SampleOutput 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> SampleOutput 
```

### `autofocus()`

``` swift
public func autofocus() -> SampleOutput 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> SampleOutput 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> SampleOutput 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> SampleOutput 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> SampleOutput 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> SampleOutput 
```

### `hidden()`

``` swift
public func hidden() -> SampleOutput 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> SampleOutput 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> SampleOutput 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> SampleOutput 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> SampleOutput 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> SampleOutput 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> SampleOutput 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> SampleOutput 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> SampleOutput 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> SampleOutput 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> SampleOutput 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> SampleOutput 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> SampleOutput 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> SampleOutput 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> SampleOutput 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> SampleOutput 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> SampleOutput 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> SampleOutput 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> SampleOutput 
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
