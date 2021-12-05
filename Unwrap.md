# Unwrap

The file contains basic functions.

``` swift
public struct Unwrap: Component 
```

# Description:

# Note:

If you about to add something to the file, stick to the official documentation to keep the code consistent.

# Authors:

Mats Moll: https://github.com/matsmoll
Mattes Mohr: https://github.com/mattesmohr

# Description:

The function is for

# References:

## Inheritance

[`Component`](./Component)

## Initializers

### `init(_:content:)`

``` swift
public init<A>(_ value: TemplateValue<A?>, @ContentBuilder<AnyContent> content: (TemplateValue<A>) -> AnyContent) 
```

## Properties

### `body`

``` swift
public var body: AnyContent 
```

## Methods

### `` `else`(content:) ``

``` swift
public func `else`(@ContentBuilder<AnyContent> content: () -> AnyContent) -> AnyContent 
```
