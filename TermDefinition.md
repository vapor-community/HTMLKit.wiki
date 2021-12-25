# TermDefinition

The element specifies a term definition.

``` swift
public struct TermDefinition: ContentNode, DescriptionElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-dd-element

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
public func accessKey(_ value: String) -> TermDefinition 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> TermDefinition 
```

### `autofocus()`

``` swift
public func autofocus() -> TermDefinition 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> TermDefinition 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> TermDefinition 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> TermDefinition 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> TermDefinition 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> TermDefinition 
```

### `hidden()`

``` swift
public func hidden() -> TermDefinition 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> TermDefinition 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> TermDefinition 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> TermDefinition 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> TermDefinition 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> TermDefinition 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> TermDefinition 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> TermDefinition 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> TermDefinition 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> TermDefinition 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> TermDefinition 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> TermDefinition 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> TermDefinition 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> TermDefinition 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> TermDefinition 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> TermDefinition 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> TermDefinition 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> TermDefinition 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> TermDefinition 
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
