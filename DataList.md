# DataList

The element represents a set of options.

``` swift
public struct DataList: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-datalist-element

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
public func accessKey(_ value: String) -> DataList 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> DataList 
```

### `autofocus()`

``` swift
public func autofocus() -> DataList 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> DataList 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> DataList 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> DataList 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> DataList 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> DataList 
```

### `hidden()`

``` swift
public func hidden() -> DataList 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> DataList 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> DataList 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> DataList 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> DataList 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> DataList 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> DataList 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> DataList 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> DataList 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> DataList 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> DataList 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> DataList 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> DataList 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> DataList 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> DataList 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> DataList 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> DataList 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> DataList 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> DataList 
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
