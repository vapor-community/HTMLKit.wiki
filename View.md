# View

The protocol is for

``` swift
public protocol View: AnyContent 
```

# Description:

# References:

## Inheritance

[`AnyContent`](./AnyContent)

## Default Implementations

### `context`

``` swift
public var context: TemplateValue<Context> 
```

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```

### `scripts`

``` swift
public var scripts: AnyContent 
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
@ContentBuilder<AnyContent> var body: AnyContent 
```
