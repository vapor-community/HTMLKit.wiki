# ContextVariable

The class is for

``` swift
@dynamicMemberLookup public class ContextVariable<Root, Value> 
```

## Initializers

### `init(value:id:rootId:escaping:)`

``` swift
public init(value: KeyPath<Root, Value>, id: String, rootId: String = "", escaping: EscapingOption = .safeHTML) 
```

## Properties

### `pathId`

``` swift
public let pathId: String
```

### `rootId`

``` swift
public let rootId: String
```

### `root`

``` swift
public let root: KeyPath<Root, Value>
```

### `escaping`

``` swift
public let escaping: EscapingOption
```

## Methods

### `escaping(_:)`

``` swift
public func escaping(_ option: EscapingOption) -> ContextVariable<Root, Value> 
```

### `append(_:)`

``` swift
public func append<V>(_ context: ContextVariable<Value, V>) throws -> ContextVariable<Root, V> 
```

### `root(_:rootId:)`

``` swift
public static func root<T>(_ value: T.Type = T.self, rootId: String = "") -> ContextVariable<T, T> 
```

### `applyEscaping(_:)`

``` swift
public func applyEscaping(_ render: String) -> String 
```
