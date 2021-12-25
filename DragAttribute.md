# DragAttribute

The protocol provides the element with the isdraggable handler.

``` swift
public protocol DragAttribute: AnyAttribute 
```

## Description

## References

https://html.spec.whatwg.org/\#attr-draggable

## Inheritance

[`AnyAttribute`](./AnyAttribute)

## Requirements

### isDraggable(\_:​)

The handler sets if the element is draggable.

``` swift
func isDraggable(_ condition: Bool) -> Self
```
