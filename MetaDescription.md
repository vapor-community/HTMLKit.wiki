# MetaDescription

The component ist for

``` swift
public struct MetaDescription: HTMLComponent, Localizable 
```

## Inheritance

[`HTMLComponent`](./HTMLComponent), [`Localizable`](./Localizable)

## Initializers

### `init(description:)`

``` swift
public init(description: () -> HTMLContent) 
```

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

### `init(description:useOpenGraphMetadata:useTwitterMetadata:)`

``` swift
public init(description: HTMLContent, useOpenGraphMetadata: Conditionable, useTwitterMetadata: Conditionable) 
```

## Properties

### `description`

``` swift
public var description: HTMLContent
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
public func useOpenGraph(metadata: Conditionable) -> MetaDescription 
```

### `useTwitter(metadata:)`

``` swift
public func useTwitter(metadata: Conditionable) -> MetaDescription 
```
