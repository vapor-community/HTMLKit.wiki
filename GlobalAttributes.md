# GlobalAttributes

The protocol provides

``` swift
public protocol GlobalAttributes 
```

## Default Implementations

### `aria(for:value:)`

``` swift
public func aria(for key: String, value: HTMLContent) -> Self 
```

### `aria(_:value:)`

``` swift
public func aria(_ key: String, value: HTMLContent) -> Self 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: HTMLContent) -> Self 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: HTMLContent) -> Self 
```

### `data(for:value:)`

``` swift
public func data(for key: String, value: HTMLContent) -> Self 
```

### `data(_:value:)`

``` swift
public func data(_ key: String, value: HTMLContent) -> Self 
```

### `isEditable(_:)`

``` swift
public func isEditable(_ value: Conditionable) -> Self 
```

### `direction(_:)`

``` swift
public func direction(_ value: TemplateValue<HTMLTextDirection>) -> Self 
```

### `direction(_:)`

``` swift
public func direction(_ value: HTMLTextDirection) -> Self 
```

### `isHidden(_:)`

``` swift
public func isHidden(_ value: Conditionable) -> Self 
```

### `id(_:)`

``` swift
public func id(_ value: HTMLContent) -> Self 
```

### `lang(_:)`

``` swift
public func lang(_ value: TemplateValue<String>) -> Self 
```

### `isSpellchecked(_:)`

``` swift
public func isSpellchecked(_ value: Conditionable) -> Self 
```

### `tabIndex(_:)`

``` swift
public func tabIndex(_ value: TemplateValue<Int>) -> Self 
```

### `title(_:)`

``` swift
public func title(_ value: HTMLContent) -> Self 
```

### `role(_:)`

``` swift
public func role(_ text: HTMLContent) -> Self 
```

### `style(css:)`

``` swift
public func style(css: HTMLContent) -> Self 
```

### `on(click:)`

``` swift
public func on(click: HTMLContent) -> Self 
```

## Requirements

### accessKey(\_:​)

``` swift
func accessKey(_ value: HTMLContent) -> Self
```

### \`class\`(\_:​)

``` swift
func `class`(_ value: HTMLContent) -> Self
```

### data(for:​value:​)

``` swift
func data(for key: String, value: HTMLContent) -> Self
```

### aria(for:​value:​)

``` swift
func aria(for key: String, value: HTMLContent) -> Self
```

### data(\_:​value:​)

``` swift
func data(_ key: String, value: HTMLContent) -> Self
```

### aria(\_:​value:​)

``` swift
func aria(_ key: String, value: HTMLContent) -> Self
```

### style(css:​)

``` swift
func style(css: HTMLContent) -> Self
```

### isEditable(\_:​)

``` swift
func isEditable(_ value: Conditionable) -> Self
```

### direction(\_:​)

``` swift
func direction(_ value: HTMLTextDirection) -> Self
```

### direction(\_:​)

``` swift
func direction(_ value: TemplateValue<HTMLTextDirection>) -> Self
```

### isHidden(\_:​)

``` swift
func isHidden(_ value: Conditionable) -> Self
```

### id(\_:​)

``` swift
func id(_ value: HTMLContent) -> Self
```

### lang(\_:​)

``` swift
func lang(_ value: TemplateValue<String>) -> Self
```

### isSpellchecked(\_:​)

``` swift
func isSpellchecked(_ value: Conditionable) -> Self
```

### tabIndex(\_:​)

``` swift
func tabIndex(_ value: TemplateValue<Int>) -> Self
```

### title(\_:​)

``` swift
func title(_ value: HTMLContent) -> Self
```

### role(\_:​)

``` swift
func role(_ text: HTMLContent) -> Self
```

### on(click:​)

``` swift
func on(click: HTMLContent) -> Self
```
