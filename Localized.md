# Localized

``` swift
public struct Localized<B>: HTML where B: Encodable 
```

## Inheritance

[`HTML`](./HTML)

## Initializers

### `init(key:context:)`

``` swift
public init(key: String, context: TemplateValue<B>) 
```

## Methods

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```
