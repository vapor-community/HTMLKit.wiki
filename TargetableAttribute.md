# TargetableAttribute

``` swift
public protocol TargetableAttribute 
```

## Default Implementations

### `target(_:)`

``` swift
public func target(_ type: TargetTypes) -> Self 
```

## Requirements

### target(\_:​)

The target attribute specifies a name or a keyword that indicates where to display the response that is received after submitting the form.
The target attribute defines a name of, or keyword for, a browsing context (e.g. tab, window, or inline frame).

``` swift
func target(_ type: TargetTypes) -> Self
```

#### Parameters

  - type: The target to add
