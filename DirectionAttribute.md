# DirectionAttribute

The protocol provides the element with the direction handler.

``` swift
public protocol DirectionAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-dir

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### direction(\_:​)

The handler specifies the element's text directionality.

``` swift
func direction(_ type: Direction) -> Self
```
