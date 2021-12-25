# Document

The element represents the the document.

``` swift
public struct Document: DocumentNode, BasicElement 
```

## Description

## References

https://dom.spec.whatwg.org/\#document-element

## Inheritance

[`AnyContent`](./AnyContent), [`BasicElement`](./BasicElement), [`DocumentNode`](./DocumentNode)

## Initializers

### `init(type:)`

``` swift
public init(type: DocumentType) 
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
