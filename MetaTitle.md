# MetaTitle

The file contains the view components.

``` swift
public struct MetaTitle: Component 
```

## Description

## Note

If you about to add something to the file, stick to the official documentation to keep the code consistent.

## Authors

Mats Moll: https://github.com/matsmoll
Mattes Mohr: https://github.com/mattesmohr

## Description

The component returns a meta element with twitter and opengraph.

## References

## Inheritance

[`Component`](./Component)

## Initializers

### `init(title:useOpenGraph:useTwitter:)`

``` swift
public init(title: TemplateValue<String>, useOpenGraph: Conditionable = true, useTwitter: Conditionable = true) 
```

## Properties

### `body`

``` swift
public var body: AnyContent 
```
