# DescriptionList

The element defines a list of terms and corresponding definitions.

``` swift
public struct DescriptionList: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-dl-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<DescriptionElement> content: () -> [DescriptionElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> DescriptionList 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> DescriptionList 
```

### `autofocus()`

``` swift
public func autofocus() -> DescriptionList 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> DescriptionList 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> DescriptionList 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> DescriptionList 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> DescriptionList 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> DescriptionList 
```

### `hidden()`

``` swift
public func hidden() -> DescriptionList 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> DescriptionList 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> DescriptionList 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> DescriptionList 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> DescriptionList 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> DescriptionList 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> DescriptionList 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> DescriptionList 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> DescriptionList 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> DescriptionList 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> DescriptionList 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> DescriptionList 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> DescriptionList 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> DescriptionList 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> DescriptionList 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> DescriptionList 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> DescriptionList 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> DescriptionList 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> DescriptionList 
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
