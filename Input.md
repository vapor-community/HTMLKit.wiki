# Input

The `<input />`element

``` swift
public struct Input: EmptyNode, AcceptAttribute, AlternativeAttribute, AutoCompleteAttribute, CheckedAttribute, DisabledAttribute, FormAttribute, FormActionAttribute, HeightAttribute, ListAttribute, MaximumValueAttribute, MaximumLengthAttribute, MinimumValueAttribute, MinimumLengthAttribute, MultipleAttribute, NameAttribute, PatternAttribute, PlaceholderAttribute, ReadyOnlyAttribute, RequiredAttribute, SizeAttribute, SourceAttribute, StepAttribute, TypeAttribute, ValueAttribute, WidthAttribute 
```

## Inheritance

[`AcceptAttribute`](./AcceptAttribute), [`AlternativeAttribute`](./AlternativeAttribute), [`AutoCompleteAttribute`](./AutoCompleteAttribute), [`CheckedAttribute`](./CheckedAttribute), [`DisabledAttribute`](./DisabledAttribute), [`FormAttribute`](./FormAttribute), [`FormActionAttribute`](./FormActionAttribute), [`HeightAttribute`](./HeightAttribute), [`ListAttribute`](./ListAttribute), [`MaximumValueAttribute`](./MaximumValueAttribute), [`MaximumLengthAttribute`](./MaximumLengthAttribute), [`MinimumValueAttribute`](./MinimumValueAttribute), [`MinimumLengthAttribute`](./MinimumLengthAttribute), [`MultipleAttribute`](./MultipleAttribute), [`NameAttribute`](./NameAttribute), [`PatternAttribute`](./PatternAttribute), [`PlaceholderAttribute`](./PlaceholderAttribute), [`ReadyOnlyAttribute`](./ReadyOnlyAttribute), [`RequiredAttribute`](./RequiredAttribute), [`SizeAttribute`](./SizeAttribute), [`SourceAttribute`](./SourceAttribute), [`StepAttribute`](./StepAttribute), [`TypeAttribute`](./TypeAttribute), [`ValueAttribute`](./ValueAttribute), [`WidthAttribute`](./WidthAttribute), [`EmptyNode`](./EmptyNode)

## Nested Type Aliases

### `NameType`

``` swift
public typealias NameType = String
```

## Initializers

### `init(type:id:)`

``` swift
public init(type: Types, id: HTMLContent) 
```

### `init(attributes:)`

``` swift
public init(attributes: [HTMLAttribute] = []) 
```

## Properties

### `name`

``` swift
public var name: String 
```

### `attributes`

``` swift
public var attributes: [HTMLAttribute]
```

## Methods

### `type(_:)`

``` swift
public func type(_ type: Types) -> Input 
```

### `isChecked(_:)`

``` swift
public func isChecked(_ condition: Conditionable) -> Input 
```
