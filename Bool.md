# Extensions on Bool

## Properties

### `renderWhenLocalizing`

``` swift
public var renderWhenLocalizing: Bool 
```

## Methods

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `evaluate(with:)`

``` swift
public func evaluate<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> Bool 
```
