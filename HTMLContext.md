# HTMLContext

The class is for

``` swift
@propertyWrapper @dynamicMemberLookup public class HTMLContext<Value> 
```

## Inheritance

[`HTMLContent`](./HTMLContent), [`Conditionable`](./Conditionable)

## Initializers

### `init(_:)`

``` swift
public init(_ value: Value.Type) 
```

## Properties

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
