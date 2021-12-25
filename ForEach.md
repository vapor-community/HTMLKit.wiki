# ForEach

The statement is for

``` swift
public struct ForEach<Values>: GlobalElement where Values: Sequence 
```

## Description

## References

## Inheritance

[`AnyContent`](./AnyContent), `GlobalElement`

## Initializers

### `init(in:content:)`

``` swift
public init(in context: TemplateValue<Values>, @ContentBuilder<AnyContent> content: (TemplateValue<Values.Element>) -> AnyContent) 
```

### `init(in:content:)`

``` swift
public init(in context: TemplateValue<Values?>, @ContentBuilder<AnyContent> content: (TemplateValue<Values.Element>) -> AnyContent) 
```

### `init(enumerated:content:)`

``` swift
public init(enumerated context: TemplateValue<Values>, @ContentBuilder<AnyContent> content: ((element: TemplateValue<Values.Element>, index: TemplateValue<Int>)) -> AnyContent) 
```

### `init(enumerated:content:)`

``` swift
public init(enumerated context: Values, @ContentBuilder<AnyContent> content: ((element: TemplateValue<Values.Element>, index: TemplateValue<Int>)) -> AnyContent) 
```

### `init(in:content:)`

``` swift
public init(in values: Values, @ContentBuilder<AnyContent> content: (TemplateValue<Values.Element>) -> AnyContent) 
```

## Properties

### `context`

``` swift
public let context: TemplateValue<Values>
```

### `content`

``` swift
public let content: AnyContent
```

### `localFormula`

``` swift
public let localFormula: Renderer.Formula
```

### `condition`

``` swift
public let condition: Conditionable
```

### `isEnumerated`

``` swift
public var isEnumerated: Bool = false
```

## Methods

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```
