# Conditionable

The protocol defines

``` swift
public protocol Conditionable: AnyContent 
```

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

## Requirements

### evaluate(with:​)

``` swift
func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool
```
