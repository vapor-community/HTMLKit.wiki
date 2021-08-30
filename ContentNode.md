# ContentNode

``` swift
public protocol ContentNode: AttributeNode 
```

## Inheritance

[`AttributeNode`](./AttributeNode)

## Default Implementations

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> Self 
```

### `scripts`

``` swift
public var scripts: HTML 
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

### content

``` swift
var content: HTML 
```

### init(attributes:​content:​)

``` swift
init(attributes: [HTMLAttribute], content: HTML)
```
