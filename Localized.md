# Localized

The struct ist for

``` swift
public struct Localized<B>: HTMLContent where B: Encodable 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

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
