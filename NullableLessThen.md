# NullableLessThen

A condition that evaluates a less then expression between a variable and a constant value

``` swift
public struct NullableLessThen<Value>: Conditionable where Value: Comparable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> Bool 
```
