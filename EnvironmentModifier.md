# EnvironmentModifier

The modifier is for

``` swift
public struct EnvironmentModifier: AnyContent 
```

## Inheritance

[`AnyContent`](./AnyContent)

## Methods

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```
