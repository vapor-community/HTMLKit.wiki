# NameAttribute

The protocol provides the element with the name handler.

``` swift
public protocol NameAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-form-name

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### NameValue

``` swift
associatedtype NameValue
```

### name(\_:​)

The func adds

``` swift
func name(_ value: NameValue) -> Self
```

### name(\_:​)

The func adds

``` swift
func name(_ value: TemplateValue<NameValue>) -> Self
```
