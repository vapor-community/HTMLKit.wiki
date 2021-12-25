# DownloadAttribute

The protocol provides the element with the download handler.

``` swift
public protocol DownloadAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-hyperlink-download

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### download()

The handler indicates that the link is used for downloading a source.

``` swift
func download() -> Self
```
