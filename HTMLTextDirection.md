# HTMLTextDirection

The text direction in HTML

``` swift
public enum HTMLTextDirection: String, HTML 
```

## Inheritance

[`HTML`](./HTML), `String`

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
