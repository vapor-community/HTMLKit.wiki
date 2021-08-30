# Author

``` swift
public struct Author: HTMLComponent, LocalizableNode 
```

## Inheritance

`HTMLComponent`, [`LocalizableNode`](./LocalizableNode)

## Initializers

### `init(author:)`

``` swift
public init(author: () -> HTML) 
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
public var body: HTML 
```

## Methods

### `twitter(handle:)`

``` swift
public func twitter(handle: TemplateValue<String>) -> Author 
```

### `twitter(handle:)`

``` swift
public func twitter(handle: TemplateValue<String?>) -> Author 
```
