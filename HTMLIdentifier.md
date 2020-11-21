# HTMLIdentifier

``` swift
public enum HTMLIdentifier
```

## Inheritance

[`HTML`](./HTML)

## Enumeration Cases

### `id`

``` swift
case id(: String)
```

### `` `class` ``

``` swift
case `class`(: String)
```

## Methods

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws
```
