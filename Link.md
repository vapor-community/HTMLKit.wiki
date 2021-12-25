# Link

The element represents a comment output.

``` swift
public struct Link: EmptyNode, HeadElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-link-element

## Inheritance

`GlobalAttributes`, [`ReferenceAttribute`](./ReferenceAttribute), [`ReferenceLanguageAttribute`](./ReferenceLanguageAttribute), [`MediaAttribute`](./MediaAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`SizesAttribute`](./SizesAttribute), [`TypeAttribute`](./TypeAttribute), [`ErrorEventAttribute`](./ErrorEventAttribute), [`LoadEventAttribute`](./LoadEventAttribute), [`AnyContent`](./AnyContent), [`HeadElement`](./HeadElement), [`EmptyNode`](./EmptyNode), [`Modifiable`](./Modifiable)

## Initializers

### `init()`

``` swift
public init() 
```

## Methods

### `onError(_:)`

``` swift
public func onError(_ value: String) -> Link 
```

### `onLoad(_:)`

``` swift
public func onLoad(_ value: String) -> Link 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Link 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Link 
```

### `autofocus()`

``` swift
public func autofocus() -> Link 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Link 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Link 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Link 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Link 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Link 
```

### `hidden()`

``` swift
public func hidden() -> Link 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Link 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Link 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Link 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Link 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Link 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Link 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Link 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Link 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Link 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Link 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Link 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Link 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Link 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Link 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Link 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Link 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Link 
```

### `reference(_:)`

``` swift
public func reference(_ value: String) -> Link 
```

### `reference(_:)`

``` swift
public func reference(_ value: TemplateValue<String>) -> Link 
```

### `referenceLanguage(_:)`

``` swift
public func referenceLanguage(_ type: Language) -> Link 
```

### `media(_:)`

``` swift
public func media(_ value: String) -> Link 
```

### `referrerPolicy(_:)`

``` swift
public func referrerPolicy(_ type: Policy) -> Link 
```

### `relationship(_:)`

``` swift
public func relationship(_ type: Relation) -> Link 
```

### `sizes(_:)`

``` swift
public func sizes(_ size: Int) -> Link 
```

### `type(_:)`

``` swift
public func type(_ value: MediaType) -> Link 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Link 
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
