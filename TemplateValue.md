# TemplateValue

The enum is for

``` swift
@propertyWrapper @dynamicMemberLookup public enum TemplateValue<Value> 
```

## Inheritance

[`AnyContent`](./AnyContent), [`Conditionable`](./Conditionable), `ExpressibleByExtendedGraphemeClusterLiteral`, `ExpressibleByIntegerLiteral`, `ExpressibleByStringLiteral`, `ExpressibleByUnicodeScalarLiteral`

## Initializers

### `init(_:)`

``` swift
public init(_ root: Value.Type) 
```

## Enumeration Cases

### `constant`

``` swift
case constant(Value)
```

### `dynamic`

``` swift
case dynamic(HTMLContext<Value>)
```

## Properties

### `wrappedValue`

``` swift
public var wrappedValue: TemplateValue 
```

### `rawValue`

``` swift
public var rawValue: String 
```

### `isDefined`

``` swift
public var isDefined: Conditionable 
```

### `isNotDefined`

``` swift
public var isNotDefined: Conditionable 
```

## Methods

### `escaping(_:)`

``` swift
public func escaping(_ option: EscapingOption) -> TemplateValue<Value> 
```

### `value(at:)`

``` swift
public func value<T>(at keyPath: KeyPath<Value, T>) -> TemplateValue<T> 
```

### `value(from:)`

``` swift
public func value<T>(from manager: Renderer.ContextManager<T>) throws -> Value 
```

### `makeOptional()`

``` swift
public func makeOptional() -> TemplateValue<Value?> 
```

### `unsafeCast(to:)`

``` swift
public func unsafeCast<T>(to type: T.Type) -> TemplateValue<T> 
```

### `root()`

``` swift
public static func root<T>() -> TemplateValue<T> 
```
