# Html

The element represents the document's root element.

``` swift
public struct Html: ContentNode, BasicElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-html-element

## Inheritance

[`AnyContent`](./AnyContent), [`BasicElement`](./BasicElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<HtmlElement> content: () -> [HtmlElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Html 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Html 
```

### `autofocus()`

``` swift
public func autofocus() -> Html 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Html 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Html 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Html 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Html 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Html 
```

### `hidden()`

``` swift
public func hidden() -> Html 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Html 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Html 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Html 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Html 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Html 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Html 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Html 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Html 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Html 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Html 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Html 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Html 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Html 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Html 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Html 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Html 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Html 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Html 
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
