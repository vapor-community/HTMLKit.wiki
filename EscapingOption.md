# EscapingOption

The different escaping options for a variable

``` swift
public enum EscapingOption: CustomDebugStringConvertible 
```

  - unsafeNone: No escaping. This will render the variable as given

  - safeHTML: This will escape characters that may cause security problems

## Inheritance

`CustomDebugStringConvertible`

## Enumeration Cases

### `unsafeNone`

``` swift
case unsafeNone
```

### `safeHTML`

``` swift
case safeHTML
```

## Properties

### `debugDescription`

``` swift
public var debugDescription: String 
```
