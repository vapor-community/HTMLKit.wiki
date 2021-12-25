# Meter

The element represents a scalar measurement within a known range, or a fractional value.

``` swift
public struct Meter: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-meter-element

## Inheritance

`GlobalAttributes`, [`HighAttribute`](./HighAttribute), [`MaximumValueAttribute`](./MaximumValueAttribute), [`MinimumValueAttribute`](./MinimumValueAttribute), [`OptimumAttribute`](./OptimumAttribute), [`ValueAttribute`](./ValueAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Meter 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Meter 
```

### `autofocus()`

``` swift
public func autofocus() -> Meter 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Meter 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Meter 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Meter 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Meter 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Meter 
```

### `hidden()`

``` swift
public func hidden() -> Meter 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Meter 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Meter 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Meter 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Meter 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Meter 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Meter 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Meter 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Meter 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Meter 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Meter 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Meter 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Meter 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Meter 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Meter 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Meter 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Meter 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Meter 
```

### `minimum(_:)`

``` swift
public func minimum(_ value: String) -> Meter 
```

### `maximum(_:)`

``` swift
public func maximum(_ value: String) -> Meter 
```

### `high(_:)`

``` swift
public func high(_ size: Int) -> Meter 
```

### `optimum(_:)`

``` swift
public func optimum(_ value: Float) -> Meter 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> Meter 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> Meter 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Meter 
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
