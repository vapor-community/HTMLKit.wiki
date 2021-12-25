# OrderedList

The element represents a list of items, where the items have been intentionally ordered.

``` swift
public struct OrderedList: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-ol-element

## Inheritance

[`ReversedAttribute`](./ReversedAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`StartAttribute`](./StartAttribute), [`TypeAttribute`](./TypeAttribute), [`BodyElement`](./BodyElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<ListElement> content: () -> [ListElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> OrderedList 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> OrderedList 
```

### `autofocus()`

``` swift
public func autofocus() -> OrderedList 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> OrderedList 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> OrderedList 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> OrderedList 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> OrderedList 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> OrderedList 
```

### `hidden()`

``` swift
public func hidden() -> OrderedList 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> OrderedList 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> OrderedList 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> OrderedList 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> OrderedList 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> OrderedList 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> OrderedList 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> OrderedList 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> OrderedList 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> OrderedList 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> OrderedList 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> OrderedList 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> OrderedList 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> OrderedList 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> OrderedList 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> OrderedList 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> OrderedList 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> OrderedList 
```

### `reversed()`

``` swift
public func reversed() -> OrderedList 
```

### `start(_:)`

``` swift
public func start(_ size: Int) -> OrderedList 
```

### `type(_:)`

``` swift
public func type(_ value: String) -> OrderedList 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> OrderedList 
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
