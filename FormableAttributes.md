# FormableAttributes

The protocol provides

``` swift
public protocol FormableAttributes 
```

## Default Implementations

### `action(_:)`

``` swift
public func action(_ value: HTMLContent) -> Self 
```

### `method(_:)`

``` swift
public func method(_ method: FormMethodTypes) -> Self 
```

### `encodeType(_:)`

``` swift
public func encodeType(_ type: FormEncodeTypes) -> Self 
```

### `isAutocomplete(_:)`

``` swift
public func isAutocomplete(_ condition: Conditionable) -> Self 
```

## Requirements

### action(\_:​)

``` swift
func action(_ value: HTMLContent) -> Self
```

### method(\_:​)

``` swift
func method(_ method: FormMethodTypes) -> Self
```

### encodeType(\_:​)

``` swift
func encodeType(_ type: FormEncodeTypes) -> Self
```

### isAutocomplete(\_:​)

``` swift
func isAutocomplete(_ condition: Conditionable) -> Self
```
