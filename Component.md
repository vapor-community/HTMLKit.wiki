# Component

The protocol is for

``` swift
public protocol Component: AnyContent 
```

# Description:

# References:

## Inheritance

[`AnyContent`](./AnyContent)

## Default Implementations

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```

### `scripts`

``` swift
public var scripts: AnyContent 
```

## Requirements

### body

``` swift
@ContentBuilder<AnyContent> var body: AnyContent 
```
