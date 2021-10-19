# HTMLTextDirection

The enum is for

``` swift
public enum HTMLTextDirection: String, HTMLContent 
```

## Inheritance

[`HTMLContent`](./HTMLContent), `String`

## Enumeration Cases

### `leftToRight`

``` swift
case leftToRight = "ltr"
```

### `rightToLeft`

``` swift
case rightToLeft = "rtl"
```

### `auto`

``` swift
case auto
```

## Methods

### `render(with:)`

``` swift
public func render<T>(with manager: HTMLRenderer.ContextManager<T>) throws -> String 
```

### `prerender(_:)`

``` swift
public func prerender(_ formula: HTMLRenderer.Formula) throws 
```
