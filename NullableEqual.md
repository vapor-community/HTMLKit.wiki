# NullableEqual

The struct is for

``` swift
public struct NullableEqual<Value>: Conditionable where Value: Equatable 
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
