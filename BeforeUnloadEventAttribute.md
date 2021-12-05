# BeforeUnloadEventAttribute

The protocol provides the element with the onbeforeunload handler.

``` swift
public protocol BeforeUnloadEventAttribute: AnyAttribute 
```

# Description:

# References:

https://html.spec.whatwg.org/\#attr-ol-reversed

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### onBeforeUnload(\_:​)

The func adds

``` swift
func onBeforeUnload(_ value: String) -> Self
```
