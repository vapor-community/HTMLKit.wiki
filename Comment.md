# Comment

The element represents a comment output.

``` swift
public struct Comment: CommentNode, GlobalElement 
```

## Description

## References

https://html.spec.whatwg.org/\#comments

## Inheritance

[`AnyContent`](./AnyContent), [`CommentNode`](./CommentNode), `GlobalElement`

## Initializers

### `init(_:)`

``` swift
public init(_ content: String) 
```

## Properties

### `content`

``` swift
public var content: String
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
