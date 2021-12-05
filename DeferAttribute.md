# DeferAttribute

The protocol provides the element with the defer handler.

``` swift
public protocol DeferAttribute: AnyAttribute 
```

# Description:

# References:

https://html.spec.whatwg.org/\#attr-script-defer

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### \`defer\`()

The handler defers the script execution.

``` swift
func `defer`() -> Self
```
