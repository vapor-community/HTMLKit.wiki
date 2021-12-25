# EnvironmentModifier

The modifier is for

``` swift
public struct EnvironmentModifier: AnyContent 
```

## Inheritance

[`AnyContent`](./AnyContent)

## Properties

### `view`

``` swift
public let view: AnyContent
```

### `locale`

``` swift
public let locale: AnyContent
```

### `localFormula`

``` swift
public let localFormula 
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
