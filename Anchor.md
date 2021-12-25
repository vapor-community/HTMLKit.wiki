# Anchor

The element represents a comment output.

``` swift
public struct Anchor: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-a-element

## Inheritance

[`DownloadAttribute`](./DownloadAttribute), `GlobalAttributes`, [`ReferenceAttribute`](./ReferenceAttribute), [`ReferenceLanguageAttribute`](./ReferenceLanguageAttribute), [`MediaAttribute`](./MediaAttribute), [`PingAttribute`](./PingAttribute), [`ReferrerPolicyAttribute`](./ReferrerPolicyAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`TargetAttribute`](./TargetAttribute), [`TypeAttribute`](./TypeAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable), [`Localizable`](./Localizable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<AnyContent> content: () -> [AnyContent]) 
```

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

## Methods

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Anchor 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Anchor 
```

### `autofocus()`

``` swift
public func autofocus() -> Anchor 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Anchor 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Anchor 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Anchor 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Anchor 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Anchor 
```

### `hidden()`

``` swift
public func hidden() -> Anchor 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Anchor 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Anchor 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Anchor 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Anchor 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Anchor 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Anchor 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Anchor 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Anchor 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Anchor 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Anchor 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Anchor 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Anchor 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Anchor 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Anchor 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Anchor 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Anchor 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Anchor 
```

### `download()`

``` swift
public func download() -> Anchor 
```

### `reference(_:)`

``` swift
public func reference(_ value: String) -> Anchor 
```

### `reference(_:)`

``` swift
public func reference(_ value: TemplateValue<String>) -> Anchor 
```

### `referenceLanguage(_:)`

``` swift
public func referenceLanguage(_ type: Language) -> Anchor 
```

### `media(_:)`

``` swift
public func media(_ value: String) -> Anchor 
```

### `ping(_:)`

``` swift
public func ping(_ value: String) -> Anchor 
```

### `referrerPolicy(_:)`

``` swift
public func referrerPolicy(_ type: Policy) -> Anchor 
```

### `relationship(_:)`

``` swift
public func relationship(_ type: Relation) -> Anchor 
```

### `target(_:)`

``` swift
public func target(_ type: Target) -> Anchor 
```

### `type(_:)`

``` swift
public func type(_ value: String) -> Anchor 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Anchor 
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
