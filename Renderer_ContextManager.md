# Renderer.ContextManager

``` swift
public class ContextManager<Context> 
```

## Initializers

### `init(rootContext:lingo:)`

``` swift
public init(rootContext: Context, lingo: Lingo? = nil) 
```

### `init(contexts:lingo:)`

``` swift
public init(contexts: [String: Any], lingo: Lingo? = nil) 
```

## Properties

### `lingo`

``` swift
public let lingo: Lingo?
```

### `locale`

``` swift
public var locale: String?
```

### `contexts`

``` swift
public var contexts: [String: Any]
```

## Methods

### `value(for:)`

``` swift
public func value<Value>(for variable: HTMLContext<Value>) throws -> Value 
```

### `set(_:for:)`

``` swift
public func set<Value>(_ context: Value, for variable: ContextVariable<Value, Value>) 
```
