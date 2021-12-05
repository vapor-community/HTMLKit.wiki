# Page

The file contains layout components.

``` swift
public protocol Page: AnyContent 
```

# Description:

# Note:

If you about to add something to the file, stick to the official documentation to keep the code consistent.

# Authors:

Mats Moll: https://github.com/matsmoll
Mattes Mohr: https://github.com/mattesmohr

# Description:

The protocol is for

# References:

## Inheritance

[`AnyContent`](./AnyContent)

## Default Implementations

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

### body

``` swift
@ContentBuilder<AnyContent> var body: AnyContent 
```
