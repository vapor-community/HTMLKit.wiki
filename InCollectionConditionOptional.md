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

## Properties

### `valuePath`

``` swift
public let valuePath: TemplateValue<Value?>
```

### `arrayPath`

``` swift
public let arrayPath: TemplateValue<[Value]>
```

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool 
```
