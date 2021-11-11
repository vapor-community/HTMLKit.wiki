# MetaTitle

The component ist for

``` swift
public struct MetaTitle: HTMLComponent, Localizable 
```

## Inheritance

[`HTMLComponent`](./HTMLComponent), [`Localizable`](./Localizable)

## Initializers

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

### `init(builder:)`

``` swift
public init(@HTMLBuilder builder: () -> HTMLContent) 
```

### `init(attributes:content:useOpenGraphMetadata:useTwitterMetadata:)`

``` swift
public init(attributes: [HTMLAttribute] = [], content: HTMLContent = "", useOpenGraphMetadata: Conditionable = true, useTwitterMetadata: Conditionable = true) 
```

## Properties

### `content`

``` swift
public let content: HTMLContent
```

### `attributes`

``` swift
public var attributes: [HTMLAttribute]
```

### `useOpenGraphMetadata`

``` swift
public let useOpenGraphMetadata: Conditionable
```

### `useTwitterMetadata`

``` swift
public let useTwitterMetadata: Conditionable
```

### `body`

``` swift
public var body: HTMLContent 
```

## Methods

### `useOpenGraph(metadata:)`

``` swift
public func useOpenGraph(metadata: Conditionable) -> MetaTitle 
```

### `useTwitter(metadata:)`

``` swift
public func useTwitter(metadata: Conditionable) -> MetaTitle 
```

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> MetaTitle 
```
