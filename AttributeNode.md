# AttributeNode

``` swift
public protocol AttributeNode: AddableAttributeNode
```

## Inheritance

[`AddableAttributeNode`](./AddableAttributeNode)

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
