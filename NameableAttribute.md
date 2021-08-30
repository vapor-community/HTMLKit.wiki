# NameableAttribute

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

Specifies the name of the element

``` swift
func name(_ value: NameType) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### name(\_:​)

Specifies the name of the element

``` swift
func name(_ value: TemplateValue<String>) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node
