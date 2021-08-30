# Document

``` swift
public struct Document: HTMLPage, AttributeNode 
```

## Inheritance

[`AttributeNode`](./AttributeNode), [`HTMLPage`](./HTMLPage)

## Initializers

### `init(type:content:)`

``` swift
public init(type: Types, @HTMLBuilder content: () -> HTML) 
```

## Properties

### `attributes`

``` swift
public var attributes: [HTMLAttribute]
```

### `body`

``` swift
public var body: HTML 
```

## Methods

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> Document 
```
