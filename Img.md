# Img

``` swift
public struct Img: DatableNode, MediaSourceableAttribute, SizableAttribute 
```

## Inheritance

[`SizableAttribute`](./SizableAttribute), [`MediaSourceableAttribute`](./MediaSourceableAttribute), [`DatableNode`](./DatableNode)

## Initializers

### `init(attributes:)`

``` swift
public init(attributes: [HTMLAttribute] = []) 
```

### `init(source:)`

``` swift
public init(source: String) 
```

### `init(source:)`

``` swift
public init(source: TemplateValue<String>) 
```

## Properties

### `name`

``` swift
public var name: String 
```

### `attributes`

``` swift
public var attributes: [HTMLAttribute]
```

## Methods

### `alt(_:)`

``` swift
public func alt(_ text: HTML) -> Img 
```
