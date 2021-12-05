# FormActionAttribute

The protocol provides the element with the formaction handler.

``` swift
public protocol FormActionAttribute: AnyAttribute 
```

# Description:

# References:

https://html.spec.whatwg.org/\#attr-fs-formaction

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### formAction(\_:​)

The handler sets the url to use for form submission.

``` swift
func formAction(_ value: String) -> Self
```
