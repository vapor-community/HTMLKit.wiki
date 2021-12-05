# Localized

The struct ist for

``` swift
public struct Localized<B>: AnyContent where B: Encodable 
```

## Inheritance

[`AnyContent`](./AnyContent)

## Initializers

### `init(key:context:)`

``` swift
public init(key: String, context: TemplateValue<B>) 
```

## Methods

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```
