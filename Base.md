# Base

Specifies the base URL/target for all relative URLs in a document

``` swift
public struct Base: DatableNode, HyperlinkReferenceAttribute
```

## Inheritance

[`HyperlinkReferenceAttribute`](./HyperlinkReferenceAttribute), [`DatableNode`](./DatableNode)

## Initializers

### `init(attributes:)`

``` swift
public init(attributes: [HTMLAttribute] = [])
```

## Properties

### `name`

``` swift
var name: String
```

### `attributes`

``` swift
var attributes: [HTMLAttribute]
```
