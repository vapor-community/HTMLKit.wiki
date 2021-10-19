# Conditionable

A protocol that makes a struct to a condition that can be used in an if

``` swift
public protocol Conditionable: HTMLContent 
```

## Inheritance

[`HTMLContent`](./HTMLContent)

## Default Implementations

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```

## Requirements

### evaluate(with:​)

Evaluates an expression with a context

``` swift
func evaluate<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> Bool
```

#### Parameters

  - context: The context to use when evaluating

#### Returns

true if the expression is correct else false
