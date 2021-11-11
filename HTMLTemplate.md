# HTMLTemplate

The protocol defines

``` swift
public protocol HTMLTemplate: HTMLContent 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

## Default Implementations

### `context`

``` swift
public var context: TemplateValue<Context> 
```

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

### Context

``` swift
associatedtype Context
```

### context

``` swift
var context: TemplateValue<Context> 
```

### body

``` swift
var body: HTMLContent 
```
