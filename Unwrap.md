# Unwrap

``` swift
public struct Unwrap: HTMLComponent 
```

## Inheritance

`HTMLComponent`

## Initializers

### `init(_:content:)`

``` swift
public init<A>(_ value: TemplateValue<A?>, @HTMLBuilder content: (TemplateValue<A>) -> HTML) 
```

## Properties

### `body`

``` swift
public var body: HTML 
```

## Methods

### `` `else`(content:) ``

``` swift
public func `else`(@HTMLBuilder content: () -> HTML) -> HTML 
```
