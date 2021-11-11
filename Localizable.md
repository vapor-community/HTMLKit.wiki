# Localizable

The protocol defines

``` swift
public protocol Localizable 
```

## Default Implementations

### `init(_:with:)`

``` swift
public init<T>(_ localizedKey: String, with context: T) where T: Encodable 
```

## Requirements

### init(\_:​)

``` swift
init(_ localizedKey: String)
```

### init(\_:​with:​)

``` swift
init<B>(_ localizedKey: String, with context: TemplateValue<B>) where B: Encodable
```
