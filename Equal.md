# Equal

A condition that evaluates an equal expression between a variable and a constant value

``` swift
public struct Equal<Value>: Conditionable where Value: Equatable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> Bool 
```
