# Document

``` swift
public struct Document: HTMLPage, AttributeNode 
```

## Inheritance

[`AttributeNode`](./AttributeNode), [`HTMLPage`](./HTMLPage)

## Initializers

### `init(type:content:)`

``` swift
public init(type: Types, @HTMLBuilder content: () -> HTMLContent) 
```

## Properties

### `attributes`

``` swift
public var attributes: [HTMLAttribute]
```

### `body`

``` swift
public var body: HTMLContent 
```

## Methods

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> Document 
```
