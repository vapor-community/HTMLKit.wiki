# IF

The file contains basic statements.

``` swift
public struct IF: GlobalElement 
```

## Description

## Note

If you about to add something to the file, stick to the official documentation to keep the code consistent.

## Authors

Mats Moll: https://github.com/matsmoll
Mattes Mohr: https://github.com/mattesmohr

## Description

The statement is for

## References

## Inheritance

[`AnyContent`](./AnyContent), `GlobalElement`

## Initializers

### `init(_:content:)`

``` swift
public init(_ condition: Conditionable, @ContentBuilder<AnyContent> content: () -> AnyContent) 
```

### `init(conditions:)`

``` swift
public init(conditions: [Condition]) 
```

## Properties

### `conditions`

``` swift
public let conditions: [Condition]
```

### `scripts`

``` swift
public var scripts: AnyContent 
```

## Methods

### `render(with:)`

``` swift
public func render<T>(with manager: Renderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: Renderer.Formula) throws 
```

### `elseIf(_:content:)`

``` swift
public func elseIf(_ condition: Conditionable, @ContentBuilder<AnyContent> content: () -> AnyContent) -> IF 
```

### `elseIf(isNil:content:)`

``` swift
public func elseIf<B>(isNil path: TemplateValue<B?>, @ContentBuilder<AnyContent> content: () -> AnyContent) -> IF 
```

### `elseIf(isNotNil:content:)`

``` swift
public func elseIf<Value>(isNotNil path: TemplateValue<Value?>, @ContentBuilder<AnyContent> content: () -> AnyContent) -> IF 
```

### `` `else`(content:) ``

``` swift
public func `else`(@ContentBuilder<AnyContent> content: () -> AnyContent) -> AnyContent 
```
