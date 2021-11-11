# Conditionable

The protocol defines

``` swift
public protocol Conditionable: HTMLContent 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

## Default Implementations

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

## Requirements

### evaluate(with:​)

``` swift
func evaluate<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> Bool
```
