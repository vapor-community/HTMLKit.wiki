# HTMLNode

The protocol defines

``` swift
public protocol HTMLNode: HTMLContent, GlobalAttributes 
```

## Inheritance

[`GlobalAttributes`](./GlobalAttributes), [`HTMLContent`](./HTMLContent)

## Default Implementations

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

### name

``` swift
var name: String 
```

### attributes

``` swift
var attributes: [HTMLAttribute] 
```

### add(\_:​withSpace:​)

``` swift
func add(_ attribute: HTMLAttribute, withSpace: Bool) -> Self
```

### add(attributes:​withSpace:​)

``` swift
func add(attributes: [HTMLAttribute], withSpace: Bool) -> Self
```

### value(of:​)

``` swift
func value(of attribute: String) -> HTMLContent?
```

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
