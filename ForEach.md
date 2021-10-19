# ForEach

A struct making it possible to have a for each loop in the template

``` swift
public struct ForEach<Values> where Values: Sequence 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

## Initializers

### `init(in:content:)`

``` swift
public init(in context: TemplateValue<Values>, @HTMLBuilder content: (TemplateValue<Values.Element>) -> HTMLContent) 
```

### `init(in:content:)`

``` swift
public init(in context: TemplateValue<Values?>, @HTMLBuilder content: (TemplateValue<Values.Element>) -> HTMLContent) 
```

### `init(enumerated:content:)`

``` swift
public init(enumerated context: TemplateValue<Values>, @HTMLBuilder content: ((element: TemplateValue<Values.Element>, index: TemplateValue<Int>)) -> HTMLContent) 
```

### `init(enumerated:content:)`

``` swift
public init(enumerated context: Values, @HTMLBuilder content: ((element: TemplateValue<Values.Element>, index: TemplateValue<Int>)) -> HTMLContent) 
```

### `init(in:content:)`

``` swift
public init(in values: Values, @HTMLBuilder content: (TemplateValue<Values.Element>) -> HTMLContent) 
```

## Properties

### `context`

``` swift
public let context: TemplateValue<Values>
```

## Methods

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```
