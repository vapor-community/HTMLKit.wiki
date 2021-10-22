# MetaDescription

The component ist for

``` swift
public struct MetaDescription: HTMLComponent, LocalizableNode 
```

## Inheritance

`HTMLComponent`, [`LocalizableNode`](./LocalizableNode)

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

## Properties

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
