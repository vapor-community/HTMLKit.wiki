# Template

The element is used to declare fragments of HTML that can be cloned and inserted in the document by script.

``` swift
public struct Template: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-template-element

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
public func accessKey(_ value: String) -> Template 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Template 
```

### `autofocus()`

``` swift
public func autofocus() -> Template 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Template 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Template 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Template 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Template 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Template 
```

### `hidden()`

``` swift
public func hidden() -> Template 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Template 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Template 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Template 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Template 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Template 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Template 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Template 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Template 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Template 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Template 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Template 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Template 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Template 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Template 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Template 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Template 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Template 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Template 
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
