# InvertCondition

A condition that is allways true

``` swift
public struct InvertCondition: Conditionable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Properties

### `condition`

``` swift
public let condition: Conditionable
```

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool 
```
