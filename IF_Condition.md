# IF.Condition

``` swift
public class Condition 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Methods

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: Renderer.ContextManager<T>) throws -> Bool 
```

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```
