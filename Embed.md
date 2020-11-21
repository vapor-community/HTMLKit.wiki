# Embed

Specifies the base URL/target for all relative URLs in a document

``` swift
public struct Embed: DatableNode, MediaSourceableAttribute, TypableAttribute, SizableAttribute
```

## Inheritance

[`TypableAttribute`](./TypableAttribute), [`SizableAttribute`](./SizableAttribute), [`MediaSourceableAttribute`](./MediaSourceableAttribute), [`DatableNode`](./DatableNode)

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
