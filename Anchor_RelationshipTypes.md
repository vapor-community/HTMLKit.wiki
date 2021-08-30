# Anchor.RelationshipTypes

``` swift
public enum RelationshipTypes: String 
```

## Inheritance

`String`

## Enumeration Cases

### `alternate`

Provides a link to an alternate representation of the document (i.e. print page, translated or mirror)

``` swift
case alternate
```

### `author`

Provides a link to the author of the document

``` swift
case author
```

### `bookmark`

Permanent URL used for bookmarking

``` swift
case bookmark
```

### `external`

Indicates that the referenced document is not part of the same site as the current document

``` swift
case external
```

### `help`

Provides a link to a help document

``` swift
case help
```

### `license`

Provides a link to licensing information for the document

``` swift
case license
```

### `next`

Provides a link to the next document in the series

``` swift
case next
```

### `noFollow`

Links to an unendorsed document, like a paid link. ("nofollow" is used by Google, to specify that the Google search spider should not follow that link)

``` swift
case noFollow = "nofollow"
```

### `noReferrer`

Requires that the browser should not send an HTTP referrer header if the user follows the hyperlink

``` swift
case noReferrer = "noreferrer"
```

### `noOpener`

Requires that any browsing context created by following the hyperlink must not have an opener browsing context

``` swift
case noOpener = "noopener"
```

### `prev`

The previous document in a selection

``` swift
case prev
```

### `search`

Links to a search tool for the document

``` swift
case search
```

### `tag`

A tag (keyword) for the current document

``` swift
case tag
```
