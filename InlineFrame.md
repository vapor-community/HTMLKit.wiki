# InlineFrame

The element represents its nested browsing context.

``` swift
public struct InlineFrame: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-iframe-element

## Inheritance

[`BodyElement`](./BodyElement), `GlobalAttributes`, [`HeightAttribute`](./HeightAttribute), [`NameAttribute`](./NameAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`SourceAttribute`](./SourceAttribute), [`WidthAttribute`](./WidthAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> InlineFrame 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> InlineFrame 
```

### `autofocus()`

``` swift
public func autofocus() -> InlineFrame 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> InlineFrame 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> InlineFrame 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> InlineFrame 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> InlineFrame 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> InlineFrame 
```

### `hidden()`

``` swift
public func hidden() -> InlineFrame 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> InlineFrame 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> InlineFrame 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> InlineFrame 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> InlineFrame 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> InlineFrame 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> InlineFrame 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> InlineFrame 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> InlineFrame 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> InlineFrame 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> InlineFrame 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> InlineFrame 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> InlineFrame 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> InlineFrame 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> InlineFrame 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> InlineFrame 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> InlineFrame 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> InlineFrame 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> InlineFrame 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> InlineFrame 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> InlineFrame 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> InlineFrame 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> InlineFrame 
```

### `referrerPolicy(_:)`

``` swift
public func referrerPolicy(_ type: Policy) -> InlineFrame 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> InlineFrame 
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
