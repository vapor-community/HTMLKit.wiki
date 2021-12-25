# ForAttribute

The protocol provides the element with the for handler.

``` swift
public protocol ForAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-label-for

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### \`for\`(\_:​)

The handler specifies the form control with wich the caption is be associated.

``` swift
func `for`(_ value: String) -> Self
```
