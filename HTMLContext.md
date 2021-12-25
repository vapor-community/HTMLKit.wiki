# HTMLContext

The class is for

``` swift
@propertyWrapper @dynamicMemberLookup public class HTMLContext<Value> 
```

## Inheritance

[`AnyContent`](./AnyContent), [`Conditionable`](./Conditionable)

## Initializers

### `init(keyPath:id:rootId:escaping:isMascadingOptional:)`

``` swift
public init<Root>(keyPath: KeyPath<Root, Value>, id: String, rootId: String = "", escaping: EscapingOption = .safeHTML, isMascadingOptional: Bool = false) 
```

### `init(keyPath:id:rootId:escaping:isMascadingOptional:)`

``` swift
public init(keyPath: AnyKeyPath, id: String, rootId: String = "", escaping: EscapingOption = .safeHTML, isMascadingOptional: Bool = false) 
```

### `init(_:)`

``` swift
public init(_ value: Value.Type) 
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

### `escaping`

``` swift
public let escaping: EscapingOption
```

### `isMascadingOptional`

``` swift
public let isMascadingOptional: Bool
```

### `keyPath`

``` swift
public let keyPath: AnyKeyPath
```

### `wrappedValue`

``` swift
public var wrappedValue: HTMLContext 
```

## Methods

### `escaping(_:)`

``` swift
public func escaping(_ option: EscapingOption) -> HTMLContext<Value> 
```

### `root(_:rootId:)`

``` swift
public static func root(_ type: Value.Type, rootId: String) -> HTMLContext<Value> 
```

### `makeOptional()`

``` swift
public func makeOptional() -> HTMLContext<Value?> 
```

### `unsafeCast(to:)`

``` swift
public func unsafeCast<T>(to type: T.Type) -> HTMLContext<T> 
```
