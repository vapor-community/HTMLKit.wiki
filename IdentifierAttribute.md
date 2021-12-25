# IdentifierAttribute

The protocol provides the element with the id handler.

``` swift
public protocol IdentifierAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#the-id-attribute

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### id(\_:​)

The handler specifies its element's unique identifier.

``` swift
func id(_ value: String) -> Self
```

### id(\_:​)

The handler specifies its element's unique identifier.

``` swift
func id(_ value: TemplateValue<String>) -> Self
```
