# DataNode

The <data> tag links the given content with a machine-readable translation.
This element provides both a machine-readable value for data processors, and a human-readable value for rendering in a browser.
Tip:​ If the content is time- or date-related, the <time> element must be used instead.

``` swift
public struct DataNode: ContentNode 
```

## Inheritance

[`ContentNode`](./ContentNode)

## Initializers

### `init(builder:)`

``` swift
public init(@HTMLBuilder builder: () -> HTML) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTML = "") 
```

## Properties

### `name`

``` swift
public var name: String 
```

### `attributes`

``` swift
public var attributes: [HTMLAttribute] = []
```

### `content`

``` swift
public var content: HTML
```
