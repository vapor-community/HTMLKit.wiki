# ContextVariable

The class is for

``` swift
@dynamicMemberLookup public class ContextVariable<Root, Value> 
```

## Methods

### `escaping(_:)`

``` swift
public func escaping(_ option: EscapingOption) -> ContextVariable<Root, Value> 
```

### `root(_:rootId:)`

``` swift
public static func root<T>(_ value: T.Type = T.self, rootId: String = "") -> ContextVariable<T, T> 
```
