# Author

The component ist for

``` swift
public struct Author: HTMLComponent, Localizable 
```

## Inheritance

[`HTMLComponent`](./HTMLComponent), [`Localizable`](./Localizable)

## Initializers

### `init(author:)`

``` swift
public init(author: () -> HTMLContent) 
```

### `init(_:)`

``` swift
public init(_ localizedKey: String) 
```

### `init(_:with:)`

``` swift
public init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B : Encodable 
```

### `init(author:handle:)`

``` swift
public init(author: HTMLContent, handle: TemplateValue<String?>) 
```

## Properties

### `author`

``` swift
public var author: HTMLContent
```

### `twitterHandle`

``` swift
@TemplateValue(String?.self)
    public var twitterHandle
```

### `body`

``` swift
public var body: HTMLContent 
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
