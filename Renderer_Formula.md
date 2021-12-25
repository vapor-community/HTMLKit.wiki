# Renderer.Formula

``` swift
public class Formula 
```

## Initializers

### `init(calendar:timeZone:)`

``` swift
public init(calendar: Calendar = .current, timeZone: TimeZone = .current) 
```

## Properties

### `ingredient`

``` swift
public var ingredient: [AnyContent]
```

### `calendar`

``` swift
public var calendar: Calendar
```

### `timeZone`

``` swift
public var timeZone: TimeZone
```

## Methods

### `add(string:)`

``` swift
public func add(string: String) 
```

### `add(mappable:)`

``` swift
public func add(mappable: AnyContent) 
```

### `render(with:lingo:)`

``` swift
public func render<T>(with context: T, lingo: Lingo?) throws -> String 
```

### `render(with:)`

``` swift
public func render<U>(with manager: ContextManager<U>) throws -> String 
```
