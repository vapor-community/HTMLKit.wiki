# UnorderedList

The element represents a list of items, where the order of the items is not important.

``` swift
public struct UnorderedList: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-ul-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<ListElement> content: () -> [ListElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> UnorderedList 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> UnorderedList 
```

### `autofocus()`

``` swift
public func autofocus() -> UnorderedList 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> UnorderedList 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> UnorderedList 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> UnorderedList 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> UnorderedList 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> UnorderedList 
```

### `hidden()`

``` swift
public func hidden() -> UnorderedList 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> UnorderedList 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> UnorderedList 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> UnorderedList 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> UnorderedList 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> UnorderedList 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> UnorderedList 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> UnorderedList 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> UnorderedList 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> UnorderedList 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> UnorderedList 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> UnorderedList 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> UnorderedList 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> UnorderedList 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> UnorderedList 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> UnorderedList 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> UnorderedList 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> UnorderedList 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> UnorderedList 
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
