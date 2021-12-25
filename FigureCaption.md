# FigureCaption

The element is used to label a figure.

``` swift
public struct FigureCaption: ContentNode, FigureElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-figcaption-element

## Inheritance

[`AnyContent`](./AnyContent), [`FigureElement`](./FigureElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> FigureCaption 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> FigureCaption 
```

### `autofocus()`

``` swift
public func autofocus() -> FigureCaption 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> FigureCaption 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> FigureCaption 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> FigureCaption 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> FigureCaption 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> FigureCaption 
```

### `hidden()`

``` swift
public func hidden() -> FigureCaption 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> FigureCaption 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> FigureCaption 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> FigureCaption 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> FigureCaption 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> FigureCaption 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> FigureCaption 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> FigureCaption 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> FigureCaption 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> FigureCaption 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> FigureCaption 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> FigureCaption 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> FigureCaption 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> FigureCaption 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> FigureCaption 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> FigureCaption 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> FigureCaption 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> FigureCaption 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> FigureCaption 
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
