# TypeAttribute

The protocol provides the element with the type handler.

``` swift
public protocol TypeAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-link-type

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### TypeValue

``` swift
associatedtype TypeValue
```

### type(\_:​)

The func adds

``` swift
func type(_ value: TypeValue) -> Self
```
