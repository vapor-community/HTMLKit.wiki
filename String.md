# Extensions on String

## Nested Type Aliases

### `RawValue`

``` swift
public typealias RawValue = String
```

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: String) 
```

## Properties

### `rawValue`

``` swift
public var rawValue: String 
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
