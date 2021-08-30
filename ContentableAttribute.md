# ContentableAttribute

``` swift
public protocol ContentableAttribute 
```

## Default Implementations

### `content(_:)`

``` swift
public func content(_ value: HTML) -> Self 
```

## Requirements

### content(\_:​)

Gives the value associated with the http-equiv or name attribute

``` swift
func content(_ value: HTML) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node
