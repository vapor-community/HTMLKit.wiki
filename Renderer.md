# Renderer

A struct containing the different formulas for the different views.

``` swift
public class Renderer 
```

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `empty`

``` swift
public static let empty 
```

### `formulaCache`

``` swift
public var formulaCache: [ObjectIdentifier: Formula]
```

### `lingo`

``` swift
public var lingo: Lingo?
```

### `calendar`

``` swift
public var calendar: Calendar 
```

### `timeZone`

``` swift
public var timeZone: TimeZone = TimeZone(secondsFromGMT: 0) ?? TimeZone.current
```

## Methods

### `render(raw:)`

``` swift
public func render<T: Page>(raw type: T.Type) throws -> String 
```

### `render(raw:with:)`

``` swift
public func render<T: View>(raw type: T.Type, with context: T.Context) throws -> String 
```

### `add(view:)`

``` swift
public func add<T: Page>(view: T) throws 
```

### `add(view:)`

``` swift
public func add<T: View>(view: T) throws 
```

### `registerLocalization(atPath:defaultLocale:)`

``` swift
public func registerLocalization(atPath path: String = "Resources/Localization", defaultLocale: String = "en") throws 
```
