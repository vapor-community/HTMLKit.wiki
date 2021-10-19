# RelationshipAttribute

The protocol provides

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

``` swift
func relationship(_ value: RelationshipTypes) -> Self
```

### RelationshipTypes

``` swift
associatedtype RelationshipTypes: RawRepresentable where RelationshipTypes.RawValue == String
```
