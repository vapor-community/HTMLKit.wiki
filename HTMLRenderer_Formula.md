# HTMLRenderer.Formula

A formula for a view
This contains the different parts to pice to gether, in order to increase the performance

``` swift
public class Formula 
```

## Methods

### `add(string:)`

Adds a static string to the formula

``` swift
public func add(string: String) 
```

#### Parameters

  - string: The string to add

### `add(mappable:)`

Adds a generic `Mappable` object

``` swift
public func add(mappable: HTMLContent) 
```

#### Parameters

  - mappable: The `Mappable` to add
