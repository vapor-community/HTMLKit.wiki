# InCollectionConditionOptional

The struct is for

``` swift
public struct InCollectionConditionOptional<Value>: Conditionable where Value: Equatable 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Initializers

### `init(value:array:)`

``` swift
public init(value: TemplateValue<Value?>, array: TemplateValue<[Value]>) 
```

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> Bool 
```
