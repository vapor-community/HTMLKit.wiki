# Equal

A condition that evaluates an equal expression between a variable and a constant value

``` swift
public struct Equal<Value>: Conditionable where Value: Equatable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Properties

### `path`

``` swift
public let path: TemplateValue<Value>
```

### `value`

``` swift
public let value: TemplateValue<Value>
```

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool 
```
