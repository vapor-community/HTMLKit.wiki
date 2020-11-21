# Types

  - [HTMLTextDirection](./HTMLTextDirection):
    The text direction in HTML
  - [TargetTypes](./TargetTypes)
  - [Equal](./Equal):
    A condition that evaluates an equal expression between a variable and a constant value
  - [NotEqual](./NotEqual):
    A condition that evaluates an not equal expression between a variable and a constant value
  - [LessThen](./LessThen):
    A condition that evaluates a less then expression between a variable and a constant value
  - [GreaterThen](./GreaterThen):
    A condition that evaluates a greater then expression between a variable and a constant value
  - [Between](./Between):
    A condition that evaluates a greater then expression between a variable and a constant value
  - [NullableEqual](./NullableEqual)
  - [NullableNotEqual](./NullableNotEqual):
    A condition that evaluates an not equal expression between a variable and a constant value
  - [NullableLessThen](./NullableLessThen):
    A condition that evaluates a less then expression between a variable and a constant value
  - [NullableGreaterThen](./NullableGreaterThen):
    A condition that evaluates a greater then expression between a variable and a constant value
  - [AndCondition](./AndCondition)
  - [OrCondition](./OrCondition)
  - [NotNullCondition](./NotNullCondition):
    A condition that evaluates a greater then expression between a variable and a constant value
  - [NotNullConditionGeneral](./NotNullConditionGeneral):
    A condition that evaluates a greater then expression between a variable and a constant value
  - [IsNullConditionGeneral](./IsNullConditionGeneral):
    A condition that evaluates a greater then expression between a variable and a constant value
  - [InCollectionCondition](./InCollectionCondition)
  - [InCollectionConditionOptional](./InCollectionConditionOptional)
  - [IsNullCondition](./IsNullCondition):
    A condition that evaluates a greater then expression between a variable and a constant value
  - [ForEach](./ForEach):
    A struct making it possible to have a for each loop in the template
  - [EscapingOption](./EscapingOption):
    The different escaping options for a variable
  - [HTMLIdentifier](./HTMLIdentifier)
  - [HTMLAttribute](./HTMLAttribute):
    An attribute on a node
  - [HTMLAttribute.Method](./HTMLAttribute_Method)
  - [Document](./Document)
  - [Document.Types](./Document_Types)
  - [HTMLRenderer](./HTMLRenderer):
    A struct containing the different formulas for the different views.
  - [HTMLRenderer.Errors](./HTMLRenderer_Errors):
    The different Errors that can happen when rendering or pre-rendering a template
  - [HTMLRenderer.ContextManager](./HTMLRenderer_ContextManager):
    Manage the different contexts
    This will remove the generic type in the render call
  - [HTMLRenderer.Formula](./HTMLRenderer_Formula):
    A formula for a view
    This contains the different parts to pice to gether, in order to increase the performance
  - [IF](./IF):
    A struct making it possible to have a if in the template
  - [IF.Condition](./IF_Condition):
    One condition in the if
  - [NoData](./NoData)
  - [Localized](./Localized)
  - [EnviromentModifier](./EnviromentModifier)
  - [HTMLContext](./HTMLContext)
  - [ContextVariable](./ContextVariable)
  - [TemplateValueMapping](./TemplateValueMapping)
  - [TemplateValue](./TemplateValue)
  - [Unwrap](./Unwrap)
  - [HTMLBuilder](./HTMLBuilder)
  - [Div](./Div)
  - [P](./P)
  - [H1](./H1)
  - [H2](./H2)
  - [H3](./H3)
  - [H4](./H4)
  - [H5](./H5)
  - [H6](./H6)
  - [Blockquote](./Blockquote)
  - [Bold](./Bold)
  - [Italic](./Italic)
  - [Small](./Small)
  - [StrikeThrough](./StrikeThrough):
    The <s> tag specifies text that is no longer correct, accurate or relevant.
    The <s> tag should not be used to define replaced or deleted text, use the <del> tag to define replaced or deleted text.
  - [Span](./Span)
  - [HTMLNode](./HTMLNode)
  - [Body](./Body)
  - [Head](./Head)
  - [Header](./Header)
  - [Title](./Title)
  - [ButtonType](./ButtonType)
  - [Button](./Button)
  - [ListItem](./ListItem)
  - [OrderedList](./OrderedList)
  - [UnorderedList](./UnorderedList)
  - [Code](./Code)
  - [Abbreviation](./Abbreviation)
  - [Address](./Address):
    The <address> tag defines the contact information for the author/owner of a document or an article.
    If the <address> element is inside the <body> element, it represents contact information for the document.
    If the <address> element is inside an <article> element, it represents contact information for that article.
    The text in the <address> element usually renders in italic. Most browsers will add a line break before and after the address element.
  - [Area](./Area)
  - [Article](./Article):
    The <article> tag specifies independent, self-contained content.
  - [Aside](./Aside):
    The <aside> tag defines some content aside from the content it is placed in.
    The aside content should be related to the surrounding content.
  - [Audio](./Audio):
    The <audio> tag defines sound, such as music or other audio streams.
    Currently, there are 3 supported file formats for the <audio> element: MP3, WAV, and OGG:
  - [Anchor](./Anchor):
    The <a> tag defines a hyperlink, which is used to link from one page to another.
  - [Anchor.RelationshipTypes](./Anchor_RelationshipTypes)
  - [Nav](./Nav)
  - [FormEncodeTypes](./FormEncodeTypes)
  - [FormMethodTypes](./FormMethodTypes)
  - [Form](./Form)
  - [Label](./Label)
  - [Script](./Script)
  - [TextArea](./TextArea)
  - [Footer](./Footer)
  - [Section](./Section)
  - [Select](./Select)
  - [Option](./Option)
  - [OptionGroup](./OptionGroup)
  - [Canvas](./Canvas)
  - [Table](./Table)
  - [TableHead](./TableHead)
  - [TableBody](./TableBody)
  - [TableRow](./TableRow)
  - [TableHeader](./TableHeader)
  - [TableCell](./TableCell)
  - [BiDirectionalIsolation](./BiDirectionalIsolation)
  - [Caption](./Caption):
    The <caption> tag defines a table caption.
    The <caption> tag must be inserted immediately after the <table> tag.
    Note: You can specify only one caption per table.
    Tip: By default, a table caption will be center-aligned above a table. However, the CSS properties text-align and caption-side can be used to align and place the caption.
  - [Cite](./Cite):
    The <cite> tag defines the title of a work (e.g. a book, a song, a movie, a TV show, a painting, a sculpture, etc.).
    Note: A person's name is not the title of a work.
  - [Column](./Column):
    The <col> tag specifies column properties for each column within a <colgroup> element.
    The <col> tag is useful for applying styles to entire columns, instead of repeating the styles for each cell, for each row.
  - [ColumnGroup](./ColumnGroup):
    The <colgroup> tag specifies a group of one or more columns in a table for formatting.
    The <colgroup> tag is useful for applying styles to entire columns, instead of repeating the styles for each cell, for each row.
    Note: The <colgroup> tag must be a child of a <table> element, after any <caption> elements and before any <thead>, <tbody>, <tfoot>, and <tr> elements.
    Tip: To define different properties to a column within a <colgroup>, use the <col> tag within the <colgroup> tag.
  - [DataNode](./DataNode):
    The <data> tag links the given content with a machine-readable translation.
    This element provides both a machine-readable value for data processors, and a human-readable value for rendering in a browser.
    Tip: If the content is time- or date-related, the <time> element must be used instead.
  - [DataList](./DataList):
    The <datalist> tag specifies a list of pre-defined options for an <input> element.
    The <datalist> tag is used to provide an "autocomplete" feature on <input> elements. Users will see a drop-down list of pre-defined options as they input data.
    Use the <input> element's list attribute to bind it together with a <datalist> element.
  - [DescriptionList](./DescriptionList):
    The <dl> tag defines a description list.
    The <dl> tag is used in conjunction with <dt> (defines terms/names) and <dd> (describes each term/name).
  - [DescriptionTerm](./DescriptionTerm):
    The <dt> tag defines a term/name in a description list.
    The <dt> tag is used in conjunction with <dl> (defines a description list) and <dd> (describes each term/name).
  - [DescriptionDetails](./DescriptionDetails):
    The <dd> tag is used to describe a term/name in a description list.
    The <dd> tag is used in conjunction with <dl> (defines a description list) and <dt> (defines terms/names).
    Inside a <dd> tag you can put paragraphs, line breaks, images, links, lists, etc.
  - [DeletedText](./DeletedText):
    The <del> tag defines text that has been deleted from a document.
  - [InsertedText](./InsertedText):
    The <ins> tag defines a text that has been inserted into a document.
    Tip: Also look at the <del> tag to markup deleted text.
    Browsers will normally strike a line through deleted text and underline inserted text.
  - [Details](./Details):
    The <details> tag specifies additional details that the user can view or hide on demand.
    The <details> tag can be used to create an interactive widget that the user can open and close. Any sort of content can be put inside the <details> tag.
    The content of a <details> element should not be visible unless the open attribute is set.
  - [Summary](./Summary)
  - [Dialog](./Dialog):
    The <dialog> tag defines a dialog box or window.
    The <dialog> element makes it easy to create popup dialogs and modals on a web page.
  - [Emphasized](./Emphasized):
    Defines emphasized text
  - [Link](./Link)
  - [Link.RelationshipTypes](./Link_RelationshipTypes)
  - [Stylesheet](./Stylesheet)
  - [Base](./Base):
    Specifies the base URL/target for all relative URLs in a document
  - [Embed](./Embed):
    Specifies the base URL/target for all relative URLs in a document
  - [BiDirectionalOverride](./BiDirectionalOverride)
  - [Img](./Img)
  - [Source](./Source)
  - [Meta](./Meta)
  - [Meta.NameType](./Meta_NameType)
  - [Description](./Description)
  - [Author](./Author)
  - [Input](./Input)
  - [Input.Types](./Input_Types)
  - [Break](./Break)
  - [FavIcon](./FavIcon)
  - [Viewport](./Viewport)
  - [Viewport.WidthMode](./Viewport_WidthMode)

# Protocols

  - [GlobalAttributes](./GlobalAttributes)
  - [TypableAttribute](./TypableAttribute)
  - [SizableAttribute](./SizableAttribute)
  - [ValueableAttribute](./ValueableAttribute)
  - [LabelAttribute](./LabelAttribute)
  - [HyperlinkReferenceAttribute](./HyperlinkReferenceAttribute)
  - [RelationshipAttribute](./RelationshipAttribute)
  - [FormInputCompanionAttributes](./FormInputCompanionAttributes)
  - [RequiredAttribute](./RequiredAttribute)
  - [PlaceholderAttribute](./PlaceholderAttribute)
  - [MediaSourceableAttribute](./MediaSourceableAttribute)
  - [NameableAttribute](./NameableAttribute)
  - [ContentableAttribute](./ContentableAttribute)
  - [OpenableAttribute](./OpenableAttribute)
  - [TargetableAttribute](./TargetableAttribute)
  - [Conditionable](./Conditionable):
    A protocol that makes a struct to a condition that can be used in an if
  - [HTML](./HTML)
  - [AddableAttributeNode](./AddableAttributeNode)
  - [AttributeNode](./AttributeNode)
  - [DatableNode](./DatableNode)
  - [ContentNode](./ContentNode)
  - [HTMLRenderable](./HTMLRenderable):
    A protocol that handles and renders HTMLKit templates
  - [LocalizableNode](./LocalizableNode)
  - [HTMLPage](./HTMLPage)
  - [HTMLTemplate](./HTMLTemplate)
  - [FormableAttributes](./FormableAttributes)
  - [LengthAttribute](./LengthAttribute)
  - [PatternAttribute](./PatternAttribute)

# Operators

  - [==(lhs:​rhs:​)](./==\(lhs:rhs:\)):
    Creates a `Equal` condition
  - [==(lhs:​rhs:​)](./==\(lhs:rhs:\)):
    Creates a `Equal` condition
  - [\!=(lhs:​rhs:​)](./!=\(lhs:rhs:\)):
    Creates a `Equal` condition
  - [\<(lhs:​rhs:​)](./%3C\(lhs:rhs:\)):
    Creates a `LessThen` condition
  - [\>(lhs:​rhs:​)](./%3E\(lhs:rhs:\)):
    Creates a `GreaterThen` condition
  - [~=(lhs:​rhs:​)](./~=\(lhs:rhs:\))
  - [~=(lhs:​rhs:​)](./~=\(lhs:rhs:\))
  - [~=(lhs:​rhs:​)](./~=\(lhs:rhs:\))
  - [~=(lhs:​rhs:​)](./~=\(lhs:rhs:\))
  - [==(lhs:​rhs:​)](./==\(lhs:rhs:\)):
    Creates a `Equal` condition
  - [\!=(lhs:​rhs:​)](./!=\(lhs:rhs:\)):
    Creates a `Equal` condition
  - [\<(lhs:​rhs:​)](./%3C\(lhs:rhs:\)):
    Creates a `LessThen` condition
  - [\>(lhs:​rhs:​)](./%3E\(lhs:rhs:\)):
    Creates a `GreaterThen` condition
  - [\>=(lhs:​rhs:​)](./%3E=\(lhs:rhs:\)):
    Creates a `GreaterThen` condition
  - [\<=(lhs:​rhs:​)](./%3C=\(lhs:rhs:\)):
    Creates a `GreaterThen` condition
  - [\>=(lhs:​rhs:​)](./%3E=\(lhs:rhs:\)):
    Creates a `GreaterThen` condition
  - [\<=(lhs:​rhs:​)](./%3C=\(lhs:rhs:\)):
    Creates a `GreaterThen` condition
  - [&&(lhs:​rhs:​)](./&&\(lhs:rhs:\)):
    Creates a `AndCondition` condition
  - [||(lhs:​rhs:​)](./%7C%7C\(lhs:rhs:\)):
    Creates a `OrCondition` condition
  - [\!(condition:​)](./!\(condition:\)):
    Creates a `InvertCondition` condition
  - [+(lhs:​rhs:​)](./+\(lhs:rhs:\)):
    Concats two values
  - [+=(lhs:​rhs:​)](./+=\(lhs:rhs:\)):
    Concats second value to the first one

# Global Typealiases

  - [HTMLComponent](./HTMLComponent)
  - [Hyperlink](./Hyperlink)
