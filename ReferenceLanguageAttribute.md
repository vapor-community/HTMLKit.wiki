# ReferenceLanguageAttribute

The protocol provides the element with the language reference handler.

``` swift
public protocol ReferenceLanguageAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-hyperlink-hreflang

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### referenceLanguage(\_:​)

The handler gives the language of the linked resource.

``` swift
func referenceLanguage(_ type: Language) -> Self
```
