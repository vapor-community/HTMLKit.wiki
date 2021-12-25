# NullableGreaterThen

A condition that evaluates a greater then expression between a variable and a constant value

``` swift
public struct NullableGreaterThen<Value>: Conditionable where Value: Comparable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Properties

### `path`

``` swift
public let path: TemplateValue<Value?>
```

### `value`

``` swift
public let value: Value
```

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool 
```
