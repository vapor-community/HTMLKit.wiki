# IF

A struct making it possible to have a if in the template

``` swift
public struct IF 
```

``` 
runtimeIf(\.name == "Name", view: ...)
```

## Inheritance

[`HTMLContent`](./HTMLContent)

## Initializers

### `init(_:content:)`

``` swift
public init(_ condition: Conditionable, @HTMLBuilder content: () -> HTMLContent) 
```

## Properties

### `scripts`

``` swift
public var scripts: HTMLContent 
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
public func elseIf(_ condition: Conditionable, @HTMLBuilder render: () -> HTMLContent) -> IF 
```

#### Parameters

  - condition: The condition to be evaluated
  - render: The view to render if true

#### Returns

returns a modified if statment

### `elseIf(isNil:render:)`

Add an else if condition

``` swift
public func elseIf<B>(isNil path: TemplateValue<B?>, @HTMLBuilder render: () -> HTMLContent) -> IF 
```

#### Parameters

  - path: The path to evaluate
  - render: The view to render if true

#### Returns

returns a modified if statment

### `elseIf(isNotNil:render:)`

Add an else if condition

``` swift
public func elseIf<Value>(isNotNil path: TemplateValue<Value?>, @HTMLBuilder render: () -> HTMLContent) -> IF 
```

#### Parameters

  - path: The path to evaluate
  - render: The view to render if true

#### Returns

returns a modified if statment

### `` `else`(render:) ``

Add an else condition

``` swift
public func `else`(@HTMLBuilder render: () -> HTMLContent) -> HTMLContent 
```

#### Parameters

  - render: The view to be rendered

#### Returns

A mappable object
