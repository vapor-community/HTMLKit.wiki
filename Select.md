# Select

The `<select>`element

``` swift
public struct Select: AttributeNode, AutoCompleteAttribute, DisabledAttribute, FormAttribute, MultipleAttribute, NameAttribute, RequiredAttribute, SizeAttribute 
```

## Inheritance

[`AutoCompleteAttribute`](./AutoCompleteAttribute), [`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`MultipleAttribute`](./MultipleAttribute), [`NameAttribute`](./NameAttribute), [`RequiredAttribute`](./RequiredAttribute), [`SizeAttribute`](./SizeAttribute), [`AttributeNode`](./AttributeNode)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
```

## Initializers

### `init(attributes:content:isMultiple:)`

``` swift
public init(attributes: [HTMLAttribute], content: HTMLContent, isMultiple: Conditionable) 
```

### `init(_:builder:)`

``` swift
public init<B>(_ elements: TemplateValue<[B]>, @HTMLBuilder builder: (TemplateValue<B>) -> HTMLContent) 
```

### `init(custom:builder:)`

``` swift
public init<B>(custom elements: TemplateValue<[B]>, @HTMLBuilder builder: (TemplateValue<B>) -> HTMLContent) 
```

### `init(builder:)`

``` swift
public init(@HTMLBuilder builder: () -> HTMLContent) 
```

### `init(_:)`

``` swift
public init<B>(_ elements: TemplateValue<[B]>) where B: HTMLContent 
```

### `init(in:)`

``` swift
public init<A>(in elements: A) where A : Sequence, A.Element : HTMLContent 
```

## Properties

### `name`

``` swift
public var name: String 
```

### `attributes`

``` swift
public var attributes: [HTMLAttribute] = []
```

### `content`

``` swift
public var content: HTMLContent
```

## Methods

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> Select 
```

### `isMultiple(_:)`

``` swift
public func isMultiple(_ isMultiple: Conditionable) -> Select 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```
