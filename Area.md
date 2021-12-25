# Area

The element defines an image map.

``` swift
public struct Area: ContentNode, MapElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-area-element

## Inheritance

[`AlternateAttribute`](./AlternateAttribute), [`CoordinatesAttribute`](./CoordinatesAttribute), [`DownloadAttribute`](./DownloadAttribute), [`ReferenceAttribute`](./ReferenceAttribute), [`PingAttribute`](./PingAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`ShapeAttribute`](./ShapeAttribute), [`TargetAttribute`](./TargetAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), `GlobalAttributes`, [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`MapElement`](./MapElement), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Area 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Area 
```

### `autofocus()`

``` swift
public func autofocus() -> Area 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Area 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Area 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Area 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Area 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Area 
```

### `hidden()`

``` swift
public func hidden() -> Area 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Area 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Area 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Area 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Area 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Area 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Area 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Area 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Area 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Area 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Area 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Area 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Area 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Area 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Area 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Area 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Area 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Area 
```

### `alternate(_:)`

``` swift
public func alternate(_ value: String) -> Area 
```

### `coordinates(_:)`

``` swift
public func coordinates(_ value: String) -> Area 
```

### `shape(_:)`

``` swift
public func shape(_ type: Shape) -> Area 
```

### `reference(_:)`

``` swift
public func reference(_ value: String) -> Area 
```

### `reference(_:)`

``` swift
public func reference(_ value: TemplateValue<String>) -> Area 
```

### `target(_:)`

``` swift
public func target(_ type: Target) -> Area 
```

### `download()`

``` swift
public func download() -> Area 
```

### `ping(_:)`

``` swift
public func ping(_ value: String) -> Area 
```

### `relationship(_:)`

``` swift
public func relationship(_ type: Relation) -> Area 
```

### `referrerPolicy(_:)`

``` swift
public func referrerPolicy(_ type: Policy) -> Area 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Area 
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
