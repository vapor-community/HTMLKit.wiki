# PatternAttribute

The protocol provides the element with the pattern handler.

``` swift
public protocol PatternAttribute: AnyAttribute 
```

# Description:

# References:

https://html.spec.whatwg.org/\#attr-input-pattern

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### pattern(\_:​)

The func adds

``` swift
func pattern(_ regex: String) -> Self
```
