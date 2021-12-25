# DateVariable

A struct that renders a data in a specified format

``` swift
public struct DateVariable: AnyContent 
```

## Inheritance

[`AnyContent`](./AnyContent)

## Properties

### `dateReference`

``` swift
public let dateReference: Reference
```

### `format`

``` swift
public var format: Format
```

## Methods

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```
