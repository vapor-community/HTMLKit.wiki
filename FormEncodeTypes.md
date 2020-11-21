# FormEncodeTypes

``` swift
public enum FormEncodeTypes
```

## Inheritance

`String`

## Enumeration Cases

### `urlEncoded`

Default. All characters are encoded before sent (spaces are converted to "+" symbols, and special characters are converted to ASCII HEX values)

``` swift
case urlEncoded
```

### `formData`

No characters are encoded. This value is required when you are using forms that have a file upload control

``` swift
case formData
```

### `plain`

Spaces are converted to "+" symbols, but no special characters are encoded

``` swift
case plain
```
