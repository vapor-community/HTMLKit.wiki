# AttributeNode

The node is for

``` swift
public protocol AttributeNode: AddableAttributeNode 
```

## Inheritance

[`AddableAttributeNode`](./AddableAttributeNode)

## Default Implementations

### `pattern(regex:)`

``` swift
public func pattern(regex: String) -> Self 
```

### `minLength(_:)`

``` swift
public func minLength(_ length: Int) -> Self 
```

### `maxLength(_:)`

``` swift
public func maxLength(_ length: Int) -> Self 
```

### `add(_:withSpace:)`

``` swift
public func add(_ attribute: HTMLAttribute, withSpace: Bool = true) -> Self 
```

### `add(attributes:withSpace:)`

``` swift
public func add(attributes: [HTMLAttribute], withSpace: Bool = true) -> Self 
```

### `value(of:)`

``` swift
public func value(of attribute: String) -> HTMLContent? 
```

### `modify(if:modifyer:)`

``` swift
public func modify(if condition: Conditionable, modifyer: (Self) -> Self) -> Self 
```

### `modify(unwrap:modifyer:)`

``` swift
public func modify<Value>(unwrap value: TemplateValue<Value?>, modifyer: (TemplateValue<Value>, Self) -> Self) -> Self 
```

### `wrapAttributes(with:)`

``` swift
public func wrapAttributes(with condition: Conditionable) -> [HTMLAttribute] 
```

## Requirements

### copy(with:​)

``` swift
func copy(with attributes: [HTMLAttribute]) -> Self
```

### modify(if:​modifyer:​)

``` swift
func modify(if condition: Conditionable, modifyer: (Self) -> Self) -> Self
```

### wrapAttributes(with:​)

``` swift
func wrapAttributes(with condition: Conditionable) -> [HTMLAttribute]
```
