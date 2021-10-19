# HTMLContent

``` swift
public protocol HTMLContent 
```

## Default Implementations

### `renderWhenLocalizing`

``` swift
public var renderWhenLocalizing: Bool 
```

### `scripts`

``` swift
public var scripts: HTMLContent 
```

### `environment(locale:)`

``` swift
public func environment(locale: String) -> EnvironmentModifier 
```

### `environment(locale:)`

``` swift
public func environment(locale: TemplateValue<String>) -> EnvironmentModifier 
```

## Requirements

### renderWhenLocalizing

A value indicating if the template should render when it is used as localization info

``` swift
var renderWhenLocalizing: Bool 
```

### render(with:​)

Renders a compiled template to an HTML document

``` swift
func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String
```

#### Parameters

  - manager: A manager that contains the context

#### Throws

If the HTML can not be rendered for some reason

#### Returns

An HTML document

### prerender(\_:​)

Brews a mappable object in to a formula

``` swift
func prerender(_ formula: HTMLRenderer.Formula) throws
```

``` 
formula.add(string: "<\(name)/>")   // A constant string
formula.add(self)                   // Not able to be predetermand
```

#### Parameters

  - formula: The formula to brew in to

#### Throws

If there occured some error

### scripts

The script needed to render the underlying HTML

``` swift
var scripts: HTMLContent 
```
