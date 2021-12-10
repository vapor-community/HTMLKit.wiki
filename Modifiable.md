# Modifiable

The protcol is for

``` swift
public protocol Modifiable 
```

## Requirements

### modify(if:​element:​)

The func is for

``` swift
func modify(if condition: Bool, element: (Self) -> Self) -> Self
```

### modify(unwrap:​element:​)

The func is for

``` swift
func modify<T>(unwrap value: TemplateValue<T?>, element: (Self, TemplateValue<T>) -> Self) -> Self
```
