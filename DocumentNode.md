# DocumentNode

The node is for

``` swift
public protocol DocumentNode: HTMLContent 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

## Default Implementations

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

## Requirements

### Content

``` swift
associatedtype Content: HTMLContent
```

### content

``` swift
var content: Content 
```
