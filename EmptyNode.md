# EmptyNode

The node is for

``` swift
public protocol EmptyNode: HTMLNode 
```

## Inheritance

[`HTMLNode`](./HTMLNode)

## Default Implementations

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> Self 
```

## Requirements

### init(attributes:​)

``` swift
init(attributes: [HTMLAttribute])
```
