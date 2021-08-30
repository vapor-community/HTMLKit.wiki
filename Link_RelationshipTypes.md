# Link.RelationshipTypes

``` swift
public enum RelationshipTypes: String 
```

## Inheritance

`String`

## Enumeration Cases

### `alternate`

Provides a link to an alternate version of the document (i.e. print page, translated or mirror).
Example:​ <link rel="alternate" type="application/atom+xml" title="W3Schools News" href="/blog/news/atom">

``` swift
case alternate
```

### `author`

Provides a link to the author of the document

``` swift
case author
```

### `dnsPrefetch`

Specifies that the browser should preemptively perform DNS resolution for the target resource's origin

``` swift
case dnsPrefetch = "dns-prefetch"
```

### `help`

Provides a link to a help document. Example:​ <link rel="help" href="/help/">

``` swift
case help
```

### `icon`

Imports an icon to represent the document.
Example:​ <link rel="icon" href="/favicon.ico" type="image/x-icon">

``` swift
case icon
```

### `license`

Provides a link to copyright information for the document

``` swift
case license
```

### `next`

Provides a link to the next document in the series

``` swift
case next
```

### `pingback`

Provides the address of the pingback server that handles pingbacks to the current document

``` swift
case pingback
```

### `preconnect`

Specifies that the browser should preemptively connect to the target resource's origin.

``` swift
case preconnect
```

### `prefetch`

Specifies that the browser should preemptively fetch and cache the target resource as it is likely to be required for a follow-up navigation

``` swift
case prefetch
```

### `preload`

Specifies that the browser agent must preemptively fetch and cache the target resource for current navigation according to the destination given by the "as" attribute (and the priority associated with that destination).

``` swift
case preload
```

### `prerender`

Specifies that the browser should pre-render (load) the specified webpage in the background. So, if the user navigates to this page, it speeds up the page load (because the page is already loaded). Warning\! This waste the user's bandwidth\! Only use prerender if it is absolutely sure that the webpage is required at some point in the user journey

``` swift
case prerender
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

### `stylesheet`

Imports a style sheet

``` swift
case stylesheet
```

### `shortcutIcon`

``` swift
case shortcutIcon = "shortcut icon"
```

### `appleTouchIcon`

``` swift
case appleTouchIcon = "apple-touch-icon"
```
