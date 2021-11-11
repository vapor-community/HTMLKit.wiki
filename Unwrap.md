# Unwrap

``` swift
public struct Unwrap: HTMLComponent 
```

## Inheritance

[`HTMLComponent`](./HTMLComponent)

## Initializers

### `init(_:content:)`

``` swift
public init<A>(_ value: TemplateValue<A?>, @HTMLBuilder content: (TemplateValue<A>) -> HTMLContent) 
```

## Properties

### `body`

``` swift
public var body: HTMLContent 
```

## Methods

### `` `else`(content:) ``

``` swift
public func `else`(@HTMLBuilder content: () -> HTMLContent) -> HTMLContent 
```
