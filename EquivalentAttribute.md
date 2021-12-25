# EquivalentAttribute

The protocol provides the element with the http-equiv handler.

``` swift
public protocol EquivalentAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-meta-http-equiv

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### equivalent(\_:​)

The handler specifiies the header cells for the element.

``` swift
func equivalent(_ value: Equivalent) -> Self
```
