# AnyContent

The protocol defines a html content.

``` swift
public protocol AnyContent 
```

## Description

## References

## Default Implementations

### `renderWhenLocalizing`

``` swift
public var renderWhenLocalizing: Bool 
```

### `scripts`

``` swift
public var scripts: AnyContent 
```

### `environment(locale:)`

``` swift
public func environment(locale: String) -> EnvironmentModifier 
```

### `environment(locale:)`

``` swift
public func environment(locale: TemplateValue<String>) -> EnvironmentModifier 
```

## Requirements

### renderWhenLocalizing

``` swift
var renderWhenLocalizing: Bool 
```

### scripts

``` swift
var scripts: AnyContent 
```

### render(with:​)

``` swift
func render<T>(with manager: Renderer.ContextManager<T>) throws -> String
```

### prerender(\_:​)

``` swift
func prerender(_ formula: Renderer.Formula) throws
```
