# IF.Condition

``` swift
public class Condition 
```

## Inheritance

[`Conditionable`](./Conditionable)

## Initializers

### `init(condition:)`

``` swift
public init(condition: Conditionable) 
```

## Properties

### `condition`

``` swift
public let condition: Conditionable
```

### `localFormula`

``` swift
public var localFormula: Renderer.Formula
```

### `view`

``` swift
public var view: AnyContent = ""
```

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
