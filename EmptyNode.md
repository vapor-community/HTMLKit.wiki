# EmptyNode

The node is for

``` swift
public protocol EmptyNode: AttributeNode 
```

## Inheritance

[`AttributeNode`](./AttributeNode)

## Default Implementations

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> Self 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

## Requirements

### name

``` swift
var name: String 
```

### init(attributes:​)

``` swift
init(attributes: [HTMLAttribute])
```
