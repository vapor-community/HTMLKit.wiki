# MetaTitle

The component ist for

``` swift
public struct MetaTitle: HTMLComponent, AttributeNode, LocalizableNode 
```

## Inheritance

[`LocalizableNode`](./LocalizableNode), [`AttributeNode`](./AttributeNode), `HTMLComponent`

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

## Properties

### `attributes`

``` swift
public var attributes: [HTMLAttribute]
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
