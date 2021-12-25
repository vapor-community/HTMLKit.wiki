# StringBuilder

The file contains the result builder for string.

``` swift
@resultBuilder public class StringBuilder 
```

## Description

## Note

If you about to add something to the file, stick to the official documentation to keep the code consistent.

## Authors

Mats Moll: https://github.com/matsmoll
Mattes Mohr: https://github.com/mattesmohr

## Description

The builder builds up a result value from a sequence of string.

## References

## Methods

### `buildBlock(_:)`

``` swift
public static func buildBlock(_ component: String...) -> String 
```

### `buildOptional(_:)`

``` swift
public static func buildOptional(_ component: String?) -> String 
```

### `buildEither(first:)`

``` swift
public static func buildEither(first component: String) -> String 
```

### `buildEither(second:)`

``` swift
public static func buildEither(second component: String) -> String 
```

### `buildArray(_:)`

``` swift
public static func buildArray(_ components: [String]) -> String 
```
