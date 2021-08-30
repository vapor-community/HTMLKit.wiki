# HTMLRenderer.Errors

The different Errors that can happen when rendering or pre-rendering a template

``` swift
public enum Errors: LocalizedError 
```

## Inheritance

`LocalizedError`

## Enumeration Cases

### `unableToFindFormula`

``` swift
case unableToFindFormula
```

### `unableToRetriveValue`

``` swift
case unableToRetriveValue
```

### `unableToRegisterKeyPath`

``` swift
case unableToRegisterKeyPath
```

### `unableToAddVariable`

``` swift
case unableToAddVariable
```

### `unableToCastVariable`

``` swift
case unableToCastVariable
```

## Properties

### `errorDescription`

``` swift
public var errorDescription: String? 
```

### `recoverySuggestion`

``` swift
public var recoverySuggestion: String? 
```
