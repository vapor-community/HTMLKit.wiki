# Image

The element represents an image.

``` swift
public struct Image: EmptyNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-img-element

## Inheritance

[`AlternateAttribute`](./AlternateAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`SourceAttribute`](./SourceAttribute), [`WidthAttribute`](./WidthAttribute), [`ErrorEventAttribute`](./ErrorEventAttribute), [`LoadEventAttribute`](./LoadEventAttribute), [`BodyElement`](./BodyElement), [`EmptyNode`](./EmptyNode), `GlobalAttributes`, [`HeightAttribute`](./HeightAttribute), [`SizesAttribute`](./SizesAttribute), [`AnyContent`](./AnyContent), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `onError(_:)`

``` swift
public func onError(_ value: String) -> Image 
```

### `onLoad(_:)`

``` swift
public func onLoad(_ value: String) -> Image 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Image 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Image 
```

### `autofocus()`

``` swift
public func autofocus() -> Image 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Image 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Image 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Image 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Image 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Image 
```

### `hidden()`

``` swift
public func hidden() -> Image 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Image 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Image 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Image 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Image 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Image 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Image 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Image 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Image 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Image 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Image 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Image 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Image 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Image 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Image 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Image 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Image 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Image 
```

### `alternate(_:)`

``` swift
public func alternate(_ value: String) -> Image 
```

### `source(_:)`

``` swift
public func source(_ value: String) -> Image 
```

### `sizes(_:)`

``` swift
public func sizes(_ size: Int) -> Image 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Image 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Image 
```

### `referrerPolicy(_:)`

``` swift
public func referrerPolicy(_ type: Policy) -> Image 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Image 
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
