# Unwrap

The function is for

``` swift
public struct Unwrap: Component 
```

## Description

## References

## Inheritance

[`Component`](./Component)

## Initializers

### `init(_:content:)`

``` swift
public init<A>(_ value: TemplateValue<A?>, @ContentBuilder<AnyContent> content: (TemplateValue<A>) -> AnyContent) 
```

### `init(content:)`

``` swift
public init(content: IF) 
```

## Properties

### `content`

``` swift
public let content: IF
```

### `body`

``` swift
public var body: AnyContent 
```

## Methods

### `` `else`(content:) ``

``` swift
public func `else`(@ContentBuilder<AnyContent> content: () -> AnyContent) -> AnyContent 
```
