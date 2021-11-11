# ContentNode

The node is for

``` swift
public protocol ContentNode: HTMLNode 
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

### `scripts`

``` swift
public var scripts: HTMLContent 
```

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

### `scripts`

``` swift
public var scripts: HTMLContent 
```

## Requirements

### Content

``` swift
associatedtype Content
```

### content

``` swift
var content: Content 
```

### init(attributes:​content:​)

``` swift
init(attributes: [HTMLAttribute], content: Content)
```
