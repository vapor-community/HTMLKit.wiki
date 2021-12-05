# Renderer

A struct containing the different formulas for the different views.

``` swift
public class Renderer 
```

``` 
try renderer.add(template: WelcomeView())           // Builds the formula
try renderer.render(WelcomeView.self)               // Renders the formula
```

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `calendar`

The calendar to use when rendering dates

``` swift
public var calendar: Calendar 
```

### `timeZone`

The time zone to use when rendering dates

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

Adds a forumla to the renderer

``` swift
public func add<T: Page>(view: T) throws 
```

``` 
try renderer.add(view: WelcomeView())
```

#### Parameters

  - view: The view type to add

#### Throws

If the pre-rendering process fails for some reason

### `add(view:)`

Adds a forumla to the renderer

``` swift
public func add<T: View>(view: T) throws 
```

``` 
try renderer.add(view: WelcomeView())
```

#### Parameters

  - view: The view type to add

#### Throws

If the pre-rendering process fails for some reason

### `registerLocalization(atPath:defaultLocale:)`

Registers a localization directory to the renderer

``` swift
public func registerLocalization(atPath path: String = "Resources/Localization", defaultLocale: String = "en") throws 
```

``` 
try renderer.registerLocalization() // Using default values
try renderer.registerLocalization(atPath: "Localization", defaultLocale: "nb")
```

#### Parameters

  - path: A relative path to the localization folder. This is by *default* set to "Resource/Localization"
  - defaultLocale: The default locale to use. This is by *default* set to "en"

#### Throws

If there is an error registrating the lingo
