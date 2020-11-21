# IF

A struct making it possible to have a if in the template

``` swift
public struct IF
```

``` 
runtimeIf(\.name == "Name", view: ...)
```

## Inheritance

[`HTML`](./HTML)

## Initializers

### `init(_:content:)`

``` swift
public init(_ condition: Conditionable, content: () -> HTML)
```

## Properties

### `scripts`

``` swift
var scripts: HTML
```

## Methods

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws
```

### `elseIf(_:render:)`

Add an else if condition

``` swift
public func elseIf(_ condition: Conditionable, render: () -> HTML) -> IF
```

#### Parameters

  - condition: The condition to be evaluated
  - render: The view to render if true

#### Returns

returns a modified if statment

### `elseIf(isNil:render:)`

Add an else if condition

``` swift
public func elseIf<B>(isNil path: TemplateValue<B?>, render: () -> HTML) -> IF
```

#### Parameters

  - path: The path to evaluate
  - render: The view to render if true

#### Returns

returns a modified if statment

### `elseIf(isNotNil:render:)`

Add an else if condition

``` swift
public func elseIf<Value>(isNotNil path: TemplateValue<Value?>, render: () -> HTML) -> IF
```

#### Parameters

  - path: The path to evaluate
  - render: The view to render if true

#### Returns

returns a modified if statment

### `` `else`(render:) ``

Add an else condition

``` swift
public func `else`(render: () -> HTML) -> HTML
```

#### Parameters

  - render: The view to be rendered

#### Returns

A mappable object
