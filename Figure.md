# Figure

The element can thus be used to annotate illustrations, diagrams, photos, code listings.

``` swift
public struct Figure: ContentNode, BodyElement 
```

# Figure

## References

https://html.spec.whatwg.org/\#the-figure-element

## Inheritance

[`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<FigureElement> content: () -> [FigureElement]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Figure 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Figure 
```

### `autofocus()`

``` swift
public func autofocus() -> Figure 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Figure 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Figure 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Figure 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Figure 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Figure 
```

### `hidden()`

``` swift
public func hidden() -> Figure 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Figure 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Figure 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Figure 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Figure 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Figure 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Figure 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Figure 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Figure 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Figure 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Figure 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Figure 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Figure 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Figure 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Figure 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Figure 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Figure 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Figure 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Figure 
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
