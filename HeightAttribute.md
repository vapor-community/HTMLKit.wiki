# HeightAttribute

The protocol provides the element with the height handler.

``` swift
public protocol HeightAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-dim-height

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### height(\_:​)

The handler sets the height of the element.

``` swift
func height(_ size: Int) -> Self
```
