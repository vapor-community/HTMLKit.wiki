# ListItem

The element represents a item of a list.

``` swift
public struct ListItem: ContentNode, ListElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-li-element

## Inheritance

[`ValueAttribute`](./ValueAttribute), [`AnyContent`](./AnyContent), `GlobalAttributes`, [`ListElement`](./ListElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> ListItem 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> ListItem 
```

### `autofocus()`

``` swift
public func autofocus() -> ListItem 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> ListItem 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> ListItem 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> ListItem 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> ListItem 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> ListItem 
```

### `hidden()`

``` swift
public func hidden() -> ListItem 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> ListItem 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> ListItem 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> ListItem 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> ListItem 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> ListItem 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> ListItem 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> ListItem 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> ListItem 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> ListItem 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> ListItem 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> ListItem 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> ListItem 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> ListItem 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> ListItem 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> ListItem 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> ListItem 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> ListItem 
```

### `value(_:)`

``` swift
public func value(_ value: String) -> ListItem 
```

### `value(_:)`

``` swift
public func value(_ value: TemplateValue<String>) -> ListItem 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> ListItem 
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
