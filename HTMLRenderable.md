# HTMLRenderable

A protocol that handles and renders HTMLKit templates

``` swift
public protocol HTMLRenderable: class 
```

## Inheritance

`class`

## Requirements

### render(raw:​with:​)

Renders a `HTMLTemplate` formula

``` swift
func render<T: HTMLTemplate>(raw type: T.Type, with context: T.Context) throws -> String
```

``` 
try renderer.render(raw: WelcomeView.self, with: WelcomeView.Context(...))
```

#### Parameters

  - type: The view type to render
  - context: The needed context to render the view with

#### Throws

If the formula do not exists, or if the rendering process fails

#### Returns

Returns a rendered view in a raw `String`

### render(raw:​)

Renders a `HTMLPage` formula

``` swift
func render<T: HTMLPage>(raw type: T.Type) throws -> String
```

``` 
try renderer.render(raw: WelcomeView.self)
```

#### Parameters

  - type: The view type to render

#### Throws

If the formula do not exists, or if the rendering process fails

#### Returns

Returns a rendered view in a raw `String`

### add(view:​)

Adds a forumla to the renderer

``` swift
func add<T: HTMLTemplate>(view: T) throws
```

``` 
try renderer.add(view: WelcomeView())
```

#### Parameters

  - view: The view type to add

#### Throws

If the pre-rendering process fails for some reason

### add(view:​)

Adds a forumla to the renderer

``` swift
func add<T: HTMLPage>(view: T) throws
```

``` 
try renderer.add(view: WelcomeView())
```

#### Parameters

  - view: The view type to add

#### Throws

If the pre-rendering process fails for some reason

### registerLocalization(atPath:​defaultLocale:​)

Registers a localization directory to the renderer

``` swift
func registerLocalization(atPath path: String, defaultLocale: String) throws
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
