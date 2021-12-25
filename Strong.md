# Strong

The element provides strong typographic emphasis.

``` swift
public struct Strong: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-strong-element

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
public func accessKey(_ value: String) -> Strong 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Strong 
```

### `autofocus()`

``` swift
public func autofocus() -> Strong 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Strong 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Strong 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Strong 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Strong 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Strong 
```

### `hidden()`

``` swift
public func hidden() -> Strong 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Strong 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Strong 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Strong 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Strong 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Strong 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Strong 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Strong 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Strong 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Strong 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Strong 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Strong 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Strong 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Strong 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Strong 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Strong 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Strong 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Strong 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Strong 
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
