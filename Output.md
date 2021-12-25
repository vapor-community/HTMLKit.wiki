# Output

The element represents the result of a calculation.

``` swift
public struct Output: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-output-element

## Inheritance

[`ForAttribute`](./ForAttribute), [`FormAttribute`](./FormAttribute), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`NameAttribute`](./NameAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Output 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Output 
```

### `autofocus()`

``` swift
public func autofocus() -> Output 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Output 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Output 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Output 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Output 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Output 
```

### `hidden()`

``` swift
public func hidden() -> Output 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Output 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Output 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Output 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Output 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Output 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Output 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Output 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Output 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Output 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Output 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Output 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Output 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Output 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Output 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Output 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Output 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Output 
```

### `` `for`(_:) ``

``` swift
public func `for`(_ value: String) -> Output 
```

### `form(_:)`

``` swift
public func form(_ value: String) -> Output 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Output 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Output 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Output 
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
