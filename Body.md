# Body

The element contains the document's content.

``` swift
public struct Body: ContentNode, HtmlElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-body-element

## Inheritance

[`AfterPrintEventAttribute`](./AfterPrintEventAttribute), [`BeforePrintEventAttribute`](./BeforePrintEventAttribute), [`BeforeUnloadEventAttribute`](./BeforeUnloadEventAttribute), [`LoadEventAttribute`](./LoadEventAttribute), [`OnlineEventAttribute`](./OnlineEventAttribute), [`AnyContent`](./AnyContent), [`HtmlElement`](./HtmlElement), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`HashChangeEventAttribute`](./HashChangeEventAttribute), [`OfflineEventAttribute`](./OfflineEventAttribute), [`PageShowEventAttribute`](./PageShowEventAttribute), [`ResizeEventAttribute`](./ResizeEventAttribute), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<BodyElement> content: () -> [BodyElement]) 
```

## Methods

### `onAfterPrint(_:)`

``` swift
public func onAfterPrint(_ value: String) -> Body 
```

### `onBeforePrint(_:)`

``` swift
public func onBeforePrint(_ value: String) -> Body 
```

### `onBeforeUnload(_:)`

``` swift
public func onBeforeUnload(_ value: String) -> Body 
```

### `onHashChange(_:)`

``` swift
public func onHashChange(_ value: String) -> Body 
```

### `onLoad(_:)`

``` swift
public func onLoad(_ value: String) -> Body 
```

### `onOffline(_:)`

``` swift
public func onOffline(_ value: String) -> Body 
```

### `onOnline(_:)`

``` swift
public func onOnline(_ value: String) -> Body 
```

### `onPageShow(_:)`

``` swift
public func onPageShow(_ value: String) -> Body 
```

### `onResize(_:)`

``` swift
public func onResize(_ value: String) -> Body 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Body 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Body 
```

### `autofocus()`

``` swift
public func autofocus() -> Body 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Body 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Body 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Body 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Body 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Body 
```

### `hidden()`

``` swift
public func hidden() -> Body 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Body 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Body 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Body 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Body 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Body 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Body 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Body 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Body 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Body 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Body 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Body 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Body 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Body 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Body 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Body 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Body 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Body 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Body 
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
