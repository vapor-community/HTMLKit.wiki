# IF

The file contains basic statements.

``` swift
public struct IF: GlobalElement 
```

# Description:

# Note:

If you about to add something to the file, stick to the official documentation to keep the code consistent.

# Authors:

Mats Moll: https://github.com/matsmoll
Mattes Mohr: https://github.com/mattesmohr

# Description:

The statement is for

# References:

## Inheritance

[`AnyContent`](./AnyContent), `GlobalElement`

## Initializers

### `init(_:content:)`

``` swift
public init(_ condition: Conditionable, @ContentBuilder<AnyContent> content: () -> AnyContent) 
```

## Properties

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

### `elseIf(_:render:)`

Add an else if condition

``` swift
public func elseIf(_ condition: Conditionable, @ContentBuilder<AnyContent> render: () -> AnyContent) -> IF 
```

#### Parameters

  - condition: The condition to be evaluated
  - render: The view to render if true

#### Returns

returns a modified if statment

### `elseIf(isNil:render:)`

Add an else if condition

``` swift
public func elseIf<B>(isNil path: TemplateValue<B?>, @ContentBuilder<AnyContent> render: () -> AnyContent) -> IF 
```

#### Parameters

  - path: The path to evaluate
  - render: The view to render if true

#### Returns

returns a modified if statment

### `elseIf(isNotNil:render:)`

Add an else if condition

``` swift
public func elseIf<Value>(isNotNil path: TemplateValue<Value?>, @ContentBuilder<AnyContent> render: () -> AnyContent) -> IF 
```

#### Parameters

  - path: The path to evaluate
  - render: The view to render if true

#### Returns

returns a modified if statment

### `` `else`(render:) ``

Add an else condition

``` swift
public func `else`(@ContentBuilder<AnyContent> render: () -> AnyContent) -> AnyContent 
```

#### Parameters

  - render: The view to be rendered

#### Returns

A mappable object
