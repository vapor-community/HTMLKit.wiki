# HTMLAttribute

An attribute on a node

``` swift
public struct HTMLAttribute 
```

``` 
HTMLAttributeNode.class("text-dark") // <... class="text-dark"/>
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

The attribute to set

``` swift
public let attribute: String
```

### `value`

The value of the attribute

``` swift
public let value: HTMLContent?
```

### `isIncluded`

A condition that evaluates if an attributes should be rendered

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
