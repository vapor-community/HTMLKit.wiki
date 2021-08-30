# GlobalAttributes

``` swift
public protocol GlobalAttributes 
```

## Default Implementations

### `aria(for:value:)`

``` swift
public func aria(for key: String, value: HTML) -> Self 
```

### `aria(_:value:)`

``` swift
public func aria(_ key: String, value: HTML) -> Self 
```

### `accessKey(_:)`

``` swift
public func accessKey(_ value: HTML) -> Self 
```

### `` `class`(_:) ``

``` swift
public func `class`(_ value: HTML) -> Self 
```

### `data(for:value:)`

``` swift
public func data(for key: String, value: HTML) -> Self 
```

### `data(_:value:)`

``` swift
public func data(_ key: String, value: HTML) -> Self 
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
public func id(_ value: HTML) -> Self 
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
public func title(_ value: HTML) -> Self 
```

### `role(_:)`

``` swift
public func role(_ text: HTML) -> Self 
```

### `style(css:)`

``` swift
public func style(css: HTML) -> Self 
```

### `on(click:)`

``` swift
public func on(click: HTML) -> Self 
```

## Requirements

### accessKey(\_:​)

The accesskey attribute specifies a shortcut key to activate/focus an element.
**Note**:​ The way of accessing the shortcut key is varying in different browsers:​

``` swift
func accessKey(_ value: HTML) -> Self
```

### \`class\`(\_:​)

Specifies one or more classnames for an element (refers to a class in a style sheet)

``` swift
func `class`(_ value: HTML) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### data(for:​value:​)

``` swift
func data(for key: String, value: HTML) -> Self
```

### aria(for:​value:​)

``` swift
func aria(for key: String, value: HTML) -> Self
```

### data(\_:​value:​)

``` swift
func data(_ key: String, value: HTML) -> Self
```

### aria(\_:​value:​)

``` swift
func aria(_ key: String, value: HTML) -> Self
```

### style(css:​)

``` swift
func style(css: HTML) -> Self
```

### isEditable(\_:​)

The contenteditable attribute specifies whether the content of an element is editable or not.
Note:​ When the contenteditable attribute is not set on an element, the element will inherit it from its parent.

``` swift
func isEditable(_ value: Conditionable) -> Self
```

### direction(\_:​)

Specifies the text direction for the content in an element

``` swift
func direction(_ value: HTMLTextDirection) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### direction(\_:​)

Specifies the text direction for the content in an element

``` swift
func direction(_ value: TemplateValue<HTMLTextDirection>) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### isHidden(\_:​)

Specifies that an element is not yet, or is no longer, relevant

``` swift
func isHidden(_ value: Conditionable) -> Self
```

#### Returns

An attribute node

### id(\_:​)

Specifies a unique id for an element

``` swift
func id(_ value: HTML) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### lang(\_:​)

Specifies the language of the element's content

``` swift
func lang(_ value: TemplateValue<String>) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### isSpellchecked(\_:​)

Specifies whether the element is to have its spelling and grammar checked or not

``` swift
func isSpellchecked(_ value: Conditionable) -> Self
```

### tabIndex(\_:​)

Specifies the tabbing order of an element

``` swift
func tabIndex(_ value: TemplateValue<Int>) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### title(\_:​)

Specifies extra information about an element

``` swift
func title(_ value: HTML) -> Self
```

#### Parameters

  - value: The value of the attribute

#### Returns

An attribute node

### role(\_:​)

ARIA defines semantics that can be applied to elements, with these divided into roles (defining a type of user interface element) and states and properties that are supported by a role.
Authors must assign an ARIA role and the appropriate states and properties to an element during its life-cycle, unless the element already has appropriate ARIA semantics (via use of an appropriate HTML element).
Addition of ARIA semantics only exposes extra information to a browser's accessibility API, and does not affect a page's DOM.

``` swift
func role(_ text: HTML) -> Self
```

#### Parameters

  - text: The role to use

### on(click:​)

The onclick attribute fires on a mouse click on the element.

``` swift
func on(click: HTML) -> Self
```
