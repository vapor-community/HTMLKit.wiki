# DeletedText

The <del> tag defines text that has been deleted from a document.

``` swift
public struct DeletedText: ContentNode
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
