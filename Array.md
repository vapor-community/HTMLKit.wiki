# Extensions on Array

## Properties

### `scripts`

``` swift
public var scripts: HTMLContent 
```

## Methods

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

### `add(attribute:)`

``` swift
public func add(attribute: HTMLAttribute) -> [HTMLAttribute] 
```

### `add(attributes:)`

``` swift
public func add(attributes: [HTMLAttribute]) -> [HTMLAttribute] 
```

### `wrapAttributes(with:)`

``` swift
public func wrapAttributes(with condition: Conditionable) -> [HTMLAttribute] 
```
