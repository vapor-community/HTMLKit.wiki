# HTMLPage

``` swift
public protocol HTMLPage: HTML 
```

## Inheritance

[`HTML`](./HTML)

## Default Implementations

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `scripts`

``` swift
public var scripts: HTML 
```

## Requirements

### body

``` swift
var body: HTML 
```
