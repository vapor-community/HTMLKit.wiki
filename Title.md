# Title

The component ist for

``` swift
public struct Title: HTMLComponent, AttributeNode, LocalizableNode 
```

## Inheritance

`HTMLComponent`, [`LocalizableNode`](./LocalizableNode), [`AttributeNode`](./AttributeNode)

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
public func useOpenGraph(metadata: Conditionable) -> Title 
```

### `useTwitter(metadata:)`

``` swift
public func useTwitter(metadata: Conditionable) -> Title 
```

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> Title 
```
