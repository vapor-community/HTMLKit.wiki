# RelationshipAttribute

``` swift
public protocol RelationshipAttribute 
```

## Default Implementations

### `relationship(_:)`

``` swift
public func relationship(_ value: RelationshipTypes) -> Self 
```

## Requirements

### relationship(\_:​)

Specifies the relationship between the current document and the linked document

``` swift
func relationship(_ value: RelationshipTypes) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### RelationshipTypes

``` swift
associatedtype RelationshipTypes: RawRepresentable where RelationshipTypes.RawValue == String
```
