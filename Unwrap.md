# Unwrap

``` swift
public struct Unwrap: HTMLComponent
```

## Inheritance

`HTMLComponent`

## Initializers

### `init(_:content:)`

``` swift
public init<A>(_ value: TemplateValue<A?>, content: (TemplateValue<A>) -> HTML)
```

## Properties

### `body`

``` swift
var body: HTML
```

## Methods

### `` `else`(content:) ``

``` swift
public func `else`(content: () -> HTML) -> HTML
```
