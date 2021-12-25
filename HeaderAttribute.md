# HeaderAttribute

The protocol provides the element with the headers handler.

``` swift
public protocol HeaderAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-tdth-headers

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### headers(\_:​)

The handler specifiies the header cells for the element.

``` swift
func headers(_ value: String) -> Self
```
