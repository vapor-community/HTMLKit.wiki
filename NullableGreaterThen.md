# NullableGreaterThen

A condition that evaluates a greater then expression between a variable and a constant value

``` swift
public struct NullableGreaterThen<Value>: Conditionable where Value: Comparable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> Bool 
```
