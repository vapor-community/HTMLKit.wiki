# NameableAttribute

The protocol provides

``` swift
public protocol NameableAttribute 
```

## Default Implementations

### `name(_:)`

``` swift
public func name(_ value: NameType) -> Self 
```

### `name(_:)`

``` swift
public func name(_ value: TemplateValue<String>) -> Self 
```

## Requirements

### NameType

``` swift
associatedtype NameType: RawRepresentable where NameType.RawValue == String
```

### name(\_:​)

``` swift
func name(_ value: NameType) -> Self
```

### name(\_:​)

``` swift
func name(_ value: TemplateValue<String>) -> Self
```
