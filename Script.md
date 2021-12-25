# Script

The element allows to include dynamic script and data blocks in a document.

``` swift
public struct Script: ContentNode, BodyElement, HeadElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-script-element

## Inheritance

[`AsynchronouslyAttribute`](./AsynchronouslyAttribute), `GlobalAttributes`, [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`SourceAttribute`](./SourceAttribute), [`TypeAttribute`](./TypeAttribute), [`ErrorEventAttribute`](./ErrorEventAttribute), [`LoadEventAttribute`](./LoadEventAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`HeadElement`](./HeadElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<String> content: () -> [String]) 
```

## Methods

### `onError(_:)`

``` swift
public func onError(_ value: String) -> Script 
```

### `onLoad(_:)`

``` swift
public func onLoad(_ value: String) -> Script 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Script 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Script 
```

### `autofocus()`

``` swift
public func autofocus() -> Script 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Script 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Script 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Script 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Script 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Script 
```

### `hidden()`

``` swift
public func hidden() -> Script 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Script 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Script 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Script 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Script 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Script 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Script 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Script 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Script 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Script 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Script 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Script 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Script 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Script 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Script 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Script 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Script 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Script 
```

### `asynchronously()`

``` swift
public func asynchronously() -> Script 
```

### `referrerPolicy(_:)`

``` swift
public func referrerPolicy(_ type: Policy) -> Script 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Script 
```

### `type(_:)`

``` swift
public func type(_ value: MediaType) -> Script 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Script 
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
