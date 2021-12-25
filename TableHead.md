# TableHead

The element represents the block of rows that consist of the column labels.

``` swift
public struct TableHead: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-thead-element

## Inheritance

[`HeightAttribute`](./HeightAttribute), [`WidthAttribute`](./WidthAttribute), [`AnyContent`](./AnyContent), [`TableElement`](./TableElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> TableHead 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> TableHead 
```

### `autofocus()`

``` swift
public func autofocus() -> TableHead 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> TableHead 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> TableHead 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> TableHead 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> TableHead 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> TableHead 
```

### `hidden()`

``` swift
public func hidden() -> TableHead 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> TableHead 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> TableHead 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> TableHead 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> TableHead 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> TableHead 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> TableHead 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> TableHead 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> TableHead 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> TableHead 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> TableHead 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> TableHead 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> TableHead 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> TableHead 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> TableHead 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> TableHead 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> TableHead 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> TableHead 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> TableHead 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> TableHead 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> TableHead 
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
