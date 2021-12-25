# HeaderCell

The element represents a header cell in a table.

``` swift
public struct HeaderCell: ContentNode, TableElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-th-element

## Inheritance

[`ColumnSpanAttribute`](./ColumnSpanAttribute), [`RowSpanAttribute`](./RowSpanAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`HeaderAttribute`](./HeaderAttribute), [`ScopeAttribute`](./ScopeAttribute), [`TableElement`](./TableElement), [`Modifiable`](./Modifiable), [`Localizable`](./Localizable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> HeaderCell 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> HeaderCell 
```

### `autofocus()`

``` swift
public func autofocus() -> HeaderCell 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> HeaderCell 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> HeaderCell 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> HeaderCell 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> HeaderCell 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> HeaderCell 
```

### `hidden()`

``` swift
public func hidden() -> HeaderCell 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> HeaderCell 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> HeaderCell 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> HeaderCell 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> HeaderCell 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> HeaderCell 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> HeaderCell 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> HeaderCell 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> HeaderCell 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> HeaderCell 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> HeaderCell 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> HeaderCell 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> HeaderCell 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> HeaderCell 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> HeaderCell 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> HeaderCell 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> HeaderCell 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> HeaderCell 
```

### `columnSpan(_:)`

``` swift
public func columnSpan(_ size: Int) -> HeaderCell 
```

### `rowSpan(_:)`

``` swift
public func rowSpan(_ size: Int) -> HeaderCell 
```

### `headers(_:)`

``` swift
public func headers(_ value: String) -> HeaderCell 
```

### `scope(_:)`

``` swift
public func scope(_ value: String) -> HeaderCell 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> HeaderCell 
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
