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

### RelationshipTypes

``` swift
associatedtype RelationshipTypes: RawRepresentable where RelationshipTypes.RawValue == String
```

### relationship(\_:​)

``` swift
func relationship(_ value: RelationshipTypes) -> Self
```
