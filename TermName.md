# TermName

The element specifies a term name.

``` swift
public struct TermName: ContentNode, DescriptionElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-dt-element

## Inheritance

[`AnyContent`](./AnyContent), [`DescriptionElement`](./DescriptionElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> TermName 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> TermName 
```

### `autofocus()`

``` swift
public func autofocus() -> TermName 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> TermName 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> TermName 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> TermName 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> TermName 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> TermName 
```

### `hidden()`

``` swift
public func hidden() -> TermName 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> TermName 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> TermName 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> TermName 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> TermName 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> TermName 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> TermName 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> TermName 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> TermName 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> TermName 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> TermName 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> TermName 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> TermName 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> TermName 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> TermName 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> TermName 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> TermName 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> TermName 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> TermName 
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
