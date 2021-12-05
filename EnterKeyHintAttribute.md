# EnterKeyHintAttribute

The protocol provides the element with the enterkeyhint handler.

``` swift
public protocol EnterKeyHintAttribute: AnyAttribute 
```

# Description:

# References:

https://html.spec.whatwg.org/\#attr-enterkeyhint

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### enterKeyHint(\_:​)

The handler specifies what action label to present for the enter key on virtual keyboards.

``` swift
func enterKeyHint(_ type: Hint) -> Self
```
