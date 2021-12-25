# TemplateValueMapping

The class is for

``` swift
public class TemplateValueMapping<B, C> 
```

## Inheritance

[`AnyContent`](./AnyContent)

## Initializers

### `init(variable:transform:)`

``` swift
public init(variable: TemplateValue<B>, transform: @escaping (B) throws -> C) 
```

## Properties

### `variable`

``` swift
public let variable: TemplateValue<B>
```

### `transform`

``` swift
public let transform: (B) throws -> C
```
