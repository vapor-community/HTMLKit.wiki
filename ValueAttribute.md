# ValueAttribute

The protocol provides the element with the value handler.

``` swift
public protocol ValueAttribute: AnyAttribute 
```

# Description:

# References:

https://html.spec.whatwg.org/\#attr-input-value

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### value(\_:​)

The func adds

``` swift
func value(_ value: String) -> Self
```

### value(\_:​)

The func adds

``` swift
func value(_ value: TemplateValue<String>) -> Self
```
