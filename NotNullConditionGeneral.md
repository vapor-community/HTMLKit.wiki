# NotNullConditionGeneral

A condition that evaluates a greater then expression between a variable and a constant value

``` swift
public struct NotNullConditionGeneral<Value>: Conditionable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Properties

### `path`

``` swift
public let path: TemplateValue<Value>
```

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool 
```
