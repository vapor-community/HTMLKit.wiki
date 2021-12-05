# ReferenceAttribute

The protocol provides the element with reference handler.

``` swift
public protocol ReferenceAttribute: AnyAttribute 
```

# Description:

# References:

https://html.spec.whatwg.org/\#attr-hyperlink-href)

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### reference(\_:​)

The handler gives the adress of the link.

``` swift
func reference(_ value: String) -> Self
```

### reference(\_:​)

The handler gives the adress of the link.

``` swift
func reference(_ value: TemplateValue<String>) -> Self
```
