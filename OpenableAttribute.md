# OpenableAttribute

``` swift
public protocol OpenableAttribute 
```

## Default Implementations

### `isOpen(_:)`

``` swift
public func isOpen(_ condition: Conditionable) -> Self 
```

## Requirements

### isOpen(\_:​)

Specifies that the dialog element is active and that the user can interact with it

``` swift
func isOpen(_ condition: Conditionable) -> Self
```

#### Parameters

  - condition: The condition if open is added
