# HTMLComponent

The protocol defines

``` swift
public protocol HTMLComponent: HTMLContent 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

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
public var scripts: HTMLContent 
```

## Requirements

### body

``` swift
var body: HTMLContent 
```
