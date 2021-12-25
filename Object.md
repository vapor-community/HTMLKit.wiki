# Object

The element represents an external resource.

``` swift
public struct Object: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-object-element

## Inheritance

[`DataAttribute`](./DataAttribute), [`FormAttribute`](./FormAttribute), `GlobalAttributes`, [`HeightAttribute`](./HeightAttribute), [`NameAttribute`](./NameAttribute), [`TypeAttribute`](./TypeAttribute), [`WidthAttribute`](./WidthAttribute), [`ErrorEventAttribute`](./ErrorEventAttribute), [`AnyContent`](./AnyContent), [`BodyElement`](./BodyElement), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<ObjectElement> content: () -> [ObjectElement]) 
```

## Methods

### `onError(_:)`

``` swift
public func onError(_ value: String) -> Object 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Object 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Object 
```

### `autofocus()`

``` swift
public func autofocus() -> Object 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Object 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Object 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Object 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Object 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Object 
```

### `hidden()`

``` swift
public func hidden() -> Object 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Object 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Object 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Object 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Object 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Object 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Object 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Object 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Object 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Object 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Object 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Object 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Object 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Object 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Object 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Object 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Object 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Object 
```

### `data(_:)`

``` swift
public func data(_ value: String) -> Object 
```

### `type(_:)`

``` swift
public func type(_ value: MediaType) -> Object 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Object 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Object 
```

### `form(_:)`

``` swift
public func form(_ value: String) -> Object 
```

### `width(_:)`

``` swift
public func width(_ size: Int) -> Object 
```

### `height(_:)`

``` swift
public func height(_ size: Int) -> Object 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Object 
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
