# HTMLContent

The protocol defines

``` swift
public protocol HTMLContent 
```

## Default Implementations

### `renderWhenLocalizing`

``` swift
public var renderWhenLocalizing: Bool 
```

### `scripts`

``` swift
public var scripts: HTMLContent 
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

### render(with:​)

``` swift
func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String
```

### prerender(\_:​)

``` swift
func prerender(_ formula: HTMLRenderer.Formula) throws
```

### scripts

``` swift
var scripts: HTMLContent 
```
