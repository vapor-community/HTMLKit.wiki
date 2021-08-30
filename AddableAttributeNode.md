# AddableAttributeNode

``` swift
public protocol AddableAttributeNode: HTML, GlobalAttributes 
```

## Inheritance

[`GlobalAttributes`](./GlobalAttributes), [`HTML`](./HTML)

## Requirements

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
func value(of attribute: String) -> HTML?
```
