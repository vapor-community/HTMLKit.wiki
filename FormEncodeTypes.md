# FormEncodeTypes

``` swift
public enum FormEncodeTypes: String 
```

## Inheritance

`String`

## Enumeration Cases

### `urlEncoded`

Default. All characters are encoded before sent (spaces are converted to "+" symbols, and special characters are converted to ASCII HEX values)

``` swift
case urlEncoded = "application/x-www-form-urlencoded"
```

### `formData`

No characters are encoded. This value is required when you are using forms that have a file upload control

``` swift
case formData = "multipart/form-data"
```

### `plain`

Spaces are converted to "+" symbols, but no special characters are encoded

``` swift
case plain = "text/plain"
```
