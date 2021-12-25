# ContentBuilder

The file contains the basic attribute handlers.

``` swift
@resultBuilder public class ContentBuilder<T> 
```

## Description

## Note

If you about to add something to the file, stick to the official documentation to keep the code consistent.

## Authors

Mats Moll: https://github.com/matsmoll
Mattes Mohr: https://github.com/mattesmohr

## Description

The builder builds up a result value from a sequence of any content.

## References

## Methods

### `buildBlock()`

``` swift
public static func buildBlock() -> [T] 
```

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ component: T...) -> [T] 
```

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ component: [T]...) -> [T] 
```
