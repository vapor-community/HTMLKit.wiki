# AndCondition

The struct is for

``` swift
public struct AndCondition: Conditionable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Properties

### `first`

``` swift
public let first: Conditionable
```

### `second`

``` swift
public let second: Conditionable
```

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool 
```
