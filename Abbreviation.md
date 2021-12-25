# Abbreviation

The element represents an abbreviation or acronym.

``` swift
public struct Abbreviation: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-abbr-element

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
public func accessKey(_ value: String) -> Abbreviation 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Abbreviation 
```

### `autofocus()`

``` swift
public func autofocus() -> Abbreviation 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Abbreviation 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Abbreviation 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Abbreviation 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Abbreviation 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Abbreviation 
```

### `hidden()`

``` swift
public func hidden() -> Abbreviation 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Abbreviation 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Abbreviation 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Abbreviation 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Abbreviation 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Abbreviation 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Abbreviation 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Abbreviation 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Abbreviation 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Abbreviation 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Abbreviation 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Abbreviation 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Abbreviation 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Abbreviation 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Abbreviation 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Abbreviation 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Abbreviation 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Abbreviation 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Abbreviation 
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
