# HTMLAttribute

The struct is for

``` swift
public struct HTMLAttribute 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

## Initializers

### `init(attribute:value:isIncluded:)`

``` swift
public init(attribute: String, value: HTMLContent?, isIncluded: Conditionable = true) 
```

## Properties

### `attribute`

``` swift
public let attribute: String
```

### `value`

``` swift
public let value: HTMLContent?
```

### `isIncluded`

``` swift
public let isIncluded: Conditionable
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
