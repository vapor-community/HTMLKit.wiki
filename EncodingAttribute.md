# EncodingAttribute

The protocol provides the element with the encoding handler.

``` swift
public protocol EncodingAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-fs-enctype

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### encoding(\_:​)

The handler specifies encoding type to use for form submission.

``` swift
func encoding(_ type: Encoding) -> Self
```
