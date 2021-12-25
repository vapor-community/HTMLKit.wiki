# Form

The element represents a comment output.

``` swift
public struct Form: ContentNode, BodyElement 
```

## Description

## References

https://html.spec.whatwg.org/\#the-form-element

## Inheritance

[`ActionAttribute`](./ActionAttribute), [`AutocompleteAttribute`](./AutocompleteAttribute), [`EncodingAttribute`](./EncodingAttribute), [`NameAttribute`](./NameAttribute), [`TargetAttribute`](./TargetAttribute), [`SubmitEventAttribute`](./SubmitEventAttribute), [`BodyElement`](./BodyElement), `GlobalAttributes`, [`MethodAttribute`](./MethodAttribute), [`RelationshipAttribute`](./RelationshipAttribute), [`ResetEventAttribute`](./ResetEventAttribute), [`AnyContent`](./AnyContent), [`ContentNode`](./ContentNode), [`Modifiable`](./Modifiable)

## Initializers

### `init(content:)`

``` swift
public init(@ContentBuilder<FormElement> content: () -> [FormElement]) 
```

## Methods

### `onReset(_:)`

``` swift
public func onReset(_ value: String) -> Form 
```

### `onSubmit(_:)`

``` swift
public func onSubmit(_ value: String) -> Form 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: String) -> Form 
```

### `autocapitalize(_:)`

``` swift
public func autocapitalize(_ type: Capitalization) -> Form 
```

### `autofocus()`

``` swift
public func autofocus() -> Form 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: String) -> Form 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ condition: Bool) -> Form 
```

### `direction(_:)`

``` swift
public func direction(_ type: Direction) -> Form 
```

### `isDraggable(_:)`

``` swift
public func isDraggable(_ condition: Bool) -> Form 
```

### `enterKeyHint(_:)`

``` swift
public func enterKeyHint(_ type: Hint) -> Form 
```

### `hidden()`

``` swift
public func hidden() -> Form 
```

### `inputMode(_:)`

``` swift
public func inputMode(_ value: String) -> Form 
```

### `` `is`(_:) ``

``` swift
public func `is`(_ value: String) -> Form 
```

### `itemId(_:)`

``` swift
public func itemId(_ value: String) -> Form 
```

### `itemProperty(_:)`

``` swift
public func itemProperty(_ value: String) -> Form 
```

### `itemReference(_:)`

``` swift
public func itemReference(_ value: String) -> Form 
```

### `itemScope(_:)`

``` swift
public func itemScope(_ value: String) -> Form 
```

### `itemType(_:)`

``` swift
public func itemType(_ value: String) -> Form 
```

### `id(_:)`

``` swift
public func id(_ value: String) -> Form 
```

### `id(_:)`

``` swift
public func id(_ value: TemplateValue<String>) -> Form 
```

### `language(_:)`

``` swift
public func language(_ type: Language) -> Form 
```

### `nonce(_:)`

``` swift
public func nonce(_ value: String) -> Form 
```

### `role(_:)`

``` swift
public func role(_ value: String) -> Form 
```

### `hasSpellCheck(_:)`

``` swift
public func hasSpellCheck(_ condition: Bool) -> Form 
```

### `style(_:)`

``` swift
public func style(_ value: String) -> Form 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: String) -> Form 
```

### `title(_:)`

``` swift
public func title(_ value: String) -> Form 
```

### `translate(_:)`

``` swift
public func translate(_ value: String) -> Form 
```

### `action(_:)`

``` swift
public func action(_ value: String) -> Form 
```

### `hasCompletion(_:)`

``` swift
public func hasCompletion(_ condition: Bool) -> Form 
```

### `encoding(_:)`

``` swift
public func encoding(_ type: Encoding) -> Form 
```

### `method(_:)`

``` swift
public func method(_ type: Method) -> Form 
```

### `name(_:)`

``` swift
public func name(_ value: String) -> Form 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Form 
```

### `target(_:)`

``` swift
public func target(_ type: Target) -> Form 
```

### `relationship(_:)`

``` swift
public func relationship(_ type: Relation) -> Form 
```

### `custom(key:value:)`

``` swift
public func custom(key: String, value: Any) -> Form 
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
