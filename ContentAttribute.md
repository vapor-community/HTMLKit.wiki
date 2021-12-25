# ContentAttribute

The protocol provides the element with the content handler.

``` swift
public protocol ContentAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-contenteditable

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### content(\_:​)

The func adds

``` swift
func content(_ value: String) -> Self
```

### content(\_:​)

The func adds

``` swift
func content(_ value: TemplateValue<String>) -> Self
```
