# Style

The `<style>`element

``` swift
public struct Style: ContentNode, TypeAttribute, MediaAttribute 
```

## Inheritance

[`MediaAttribute`](./MediaAttribute), [`TypeAttribute`](./TypeAttribute), [`ContentNode`](./ContentNode)

## Initializers

### `init(content:)`

``` swift
public init(content: () -> String) 
```

### `init(attributes:content:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: String = "") 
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
public var content: String
```
