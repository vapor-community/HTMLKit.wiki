# DescriptionTerm

The <dt> tag defines a term/name in a description list.
The <dt> tag is used in conjunction with <dl> (defines a description list) and <dd> (describes each term/name).

``` swift
public struct DescriptionTerm: ContentNode
```

## Inheritance

[`ContentNode`](./ContentNode)

## Initializers

### `init(builder:)`

``` swift
public init(builder: () -> HTML)
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTML = "")
```

## Properties

### `name`

``` swift
var name: String
```

### `attributes`

``` swift
var attributes: [HTMLAttribute] = []
```

### `content`

``` swift
var content: HTML
```
