# NullableNotEqual

A condition that evaluates an not equal expression between a variable and a constant value

``` swift
public struct NullableNotEqual<Value>: Conditionable where Value: Equatable 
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
