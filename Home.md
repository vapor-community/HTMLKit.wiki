# Types

  - [IF.Condition](./IF_Condition):
    One condition in the if
  - [HTMLBuilder](./HTMLBuilder)
  - [HTMLRenderer](./HTMLRenderer):
    A struct containing the different formulas for the different views.
  - [HTMLRenderer.ContextManager](./HTMLRenderer_ContextManager):
    Manage the different contexts
    This will remove the generic type in the render call
  - [HTMLRenderer.Formula](./HTMLRenderer_Formula):
    A formula for a view
    This contains the different parts to pice to gether, in order to increase the performance
  - [HTMLContext](./HTMLContext)
  - [ContextVariable](./ContextVariable)
  - [TemplateValueMapping](./TemplateValueMapping)
  - [Viewport.WidthMode](./Viewport_WidthMode)
  - [Link.RelationshipTypes](./Link_RelationshipTypes)
  - [Meta.NameType](./Meta_NameType)
  - [Anchor.RelationshipTypes](./Anchor_RelationshipTypes)
  - [Input.Types](./Input_Types)
  - [TargetTypes](./TargetTypes):
    The enum is for
  - [HTMLTextDirection](./HTMLTextDirection):
    The enum is for
  - [FormEncodeTypes](./FormEncodeTypes):
    The enum is for
  - [FormMethodTypes](./FormMethodTypes):
    The enum is for
  - [ButtonType](./ButtonType):
    The enum is for
  - [EscapingOption](./EscapingOption):
    The different escaping options for a variable
  - [HTMLAttribute.Method](./HTMLAttribute_Method)
  - [Document.Types](./Document_Types)
  - [HTMLRenderer.Errors](./HTMLRenderer_Errors):
    The different Errors that can happen when rendering or pre-rendering a template
  - [TemplateValue](./TemplateValue)
  - [Title](./Title):
    The component ist for
  - [Stylesheet](./Stylesheet):
    The component ist for
  - [Description](./Description):
    The component ist for
  - [FavIcon](./FavIcon):
    The component ist for
  - [Viewport](./Viewport):
    The component ist for
  - [Author](./Author):
    The component ist for
  - [Head](./Head):
    The `<head>`element
  - [Base](./Base):
    The `<base />`element
  - [Link](./Link):
    The `<link />`element
  - [Meta](./Meta):
    The `<meta />`element
  - [Body](./Body):
    The `<body>`element
  - [Article](./Article):
    The `<article>`element
  - [Section](./Section):
    The `<section>`element
  - [Navigation](./Navigation):
    The `<nav>`element
  - [Aside](./Aside):
    The `<aside>`element
  - [Heading1](./Heading1):
    The `<h1>`element
  - [Heading2](./Heading2):
    The `<h2>`element
  - [Heading3](./Heading3):
    The `<h3>`element
  - [Heading4](./Heading4):
    The `<h4>`element
  - [Heading5](./Heading5):
    The `<h5>`element
  - [Heading6](./Heading6):
    The `<h6>`element
  - [Header](./Header):
    The `<header>`element
  - [Footer](./Footer):
    The `<footer>`element
  - [Address](./Address):
    The `<adress>`element
  - [Paragraph](./Paragraph):
    The `<p>`element
  - [Blockquote](./Blockquote):
    The `<blockquote>`element
  - [OrderedList](./OrderedList):
    The `<ol>`element
  - [UnorderedList](./UnorderedList):
    The `<ul>`element
  - [ListItem](./ListItem):
    The `<li>`element
  - [DescriptionList](./DescriptionList):
    The `<dl>`element
  - [TermName](./TermName):
    The `<dt>`element
  - [TermDefinition](./TermDefinition):
    The `<dd>`element
  - [Main](./Main):
    The `<main>`element
  - [Division](./Division):
    The `<div>`element
  - [Anchor](./Anchor):
    The `<a>`element
  - [Emphasize](./Emphasize):
    The `<em>`element
  - [Small](./Small):
    The `<small>`element
  - [StrikeThrough](./StrikeThrough):
    The `<s>`element
  - [Cite](./Cite):
    The `<cite>`element
  - [Abbreviation](./Abbreviation):
    The `<abbr>`element
  - [Data](./Data):
    The `<data>`element
  - [Code](./Code):
    The `<code>`element
  - [Italic](./Italic):
    The `<i>`element
  - [Bold](./Bold):
    The `<b>`element
  - [Bdi](./Bdi):
    The `<bdi>`element
  - [Bdo](./Bdo):
    The `<bdo />`element
  - [Span](./Span):
    The `<span>`element
  - [LineBreak](./LineBreak):
    The `<br />`element
  - [InsertedText](./InsertedText):
    The `<ins>`element
  - [DeletedText](./DeletedText):
    The `<del>`element
  - [Source](./Source):
    The `<source />`element
  - [Image](./Image):
    The `<img />`element
  - [Embed](./Embed):
    The `<embed />`element
  - [Audio](./Audio):
    The `<ins>`element
  - [Area](./Area):
    The `<area>`element
  - [Table](./Table):
    The `<table>`element
  - [Caption](./Caption):
    The `<caption>`element
  - [ColumnGroup](./ColumnGroup):
    The `<colgroup>`element
  - [Column](./Column):
    The `<col>`element
  - [TableBody](./TableBody):
    The `<tbody>`element
  - [TableHead](./TableHead):
    The `<thead>`element
  - [TableRow](./TableRow):
    The `<tr>`element
  - [DataCell](./DataCell):
    The `<td>`element
  - [HeaderCell](./HeaderCell):
    The `<th>`element
  - [Form](./Form):
    The `<form>`element
  - [Label](./Label):
    The `<label>`element
  - [Input](./Input):
    The `<input />`element
  - [Button](./Button):
    The `<button>`element
  - [Select](./Select):
    The `<select>`element
  - [DataList](./DataList):
    The `<datalist>`element
  - [OptionGroup](./OptionGroup):
    The `<optgroup>`element
  - [Option](./Option):
    The `<option>`element
  - [TextArea](./TextArea):
    The `<textarea>`element
  - [Details](./Details):
    The `<details>`element
  - [Summary](./Summary):
    The `<summary>`element
  - [Dialog](./Dialog):
    The `<dialog>`element
  - [Script](./Script):
    The `<script>`element
  - [Canvas](./Canvas):
    The `<canvas>`element
  - [IF](./IF):
    A struct making it possible to have a if in the template
  - [Unwrap](./Unwrap)
  - [ForEach](./ForEach):
    A struct making it possible to have a for each loop in the template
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
  - [HTMLAttribute](./HTMLAttribute):
    An attribute on a node
  - [Document](./Document)
  - [HTMLNode](./HTMLNode)
  - [NoData](./NoData)
  - [Localized](./Localized)
  - [EnvironmentModifier](./EnvironmentModifier)

# Protocols

  - [GlobalAttributes](./GlobalAttributes):
    The protocol provides
  - [TypableAttribute](./TypableAttribute):
    The protocol provides
  - [SizableAttribute](./SizableAttribute):
    The protocol provides
  - [ValueableAttribute](./ValueableAttribute):
    The protocol provides
  - [LabelAttribute](./LabelAttribute):
    The protocol provides
  - [HyperlinkReferenceAttribute](./HyperlinkReferenceAttribute):
    The protocol provides
  - [RelationshipAttribute](./RelationshipAttribute):
    The protocol provides
  - [FormInputCompanionAttributes](./FormInputCompanionAttributes):
    The protocol provides
  - [RequiredAttribute](./RequiredAttribute):
    The protocol provides
  - [PlaceholderAttribute](./PlaceholderAttribute):
    The protocol provides
  - [MediaSourceableAttribute](./MediaSourceableAttribute):
    The protocol provides
  - [NameableAttribute](./NameableAttribute):
    The protocol provides
  - [ContentableAttribute](./ContentableAttribute):
    The protocol provides
  - [OpenableAttribute](./OpenableAttribute):
    The protocol provides
  - [TargetableAttribute](./TargetableAttribute):
    The protocol provides
  - [PatternAttribute](./PatternAttribute):
    The protocol provides
  - [LengthAttribute](./LengthAttribute):
    The protocol provides
  - [FormableAttributes](./FormableAttributes):
    The protocol provides
  - [Conditionable](./Conditionable):
    A protocol that makes a struct to a condition that can be used in an if
  - [HTMLContent](./HTMLContent)
  - [HTMLRenderable](./HTMLRenderable):
    A protocol that handles and renders HTMLKit templates
  - [LocalizableNode](./LocalizableNode)
  - [ContentNode](./ContentNode):
    The node is for
  - [EmptyNode](./EmptyNode):
    The node is for
  - [AttributeNode](./AttributeNode):
    The node is for
  - [AddableAttributeNode](./AddableAttributeNode):
    The node is for
  - [HTMLPage](./HTMLPage)
  - [HTMLTemplate](./HTMLTemplate)

# Global Typealiases

  - [Nav](./Nav)
  - [H1](./H1)
  - [H2](./H2)
  - [H3](./H3)
  - [H4](./H4)
  - [H5](./H5)
  - [H6](./H6)
  - [P](./P)
  - [Ol](./Ol)
  - [Ul](./Ul)
  - [Li](./Li)
  - [Dl](./Dl)
  - [Dt](./Dt)
  - [Dd](./Dd)
  - [Div](./Div)
  - [A](./A)
  - [Em](./Em)
  - [S](./S)
  - [Abbr](./Abbr)
  - [I](./I)
  - [B](./B)
  - [Br](./Br)
  - [Ins](./Ins)
  - [Del](./Del)
  - [Img](./Img)
  - [Colgroup](./Colgroup)
  - [Col](./Col)
  - [Tbody](./Tbody)
  - [Thead](./Thead)
  - [Tr](./Tr)
  - [Td](./Td)
  - [Th](./Th)
  - [Optgroup](./Optgroup)
  - [HTMLComponent](./HTMLComponent)

# Extensions

  - [Array](./Array)
  - [Bool](./Bool)
  - [Double](./Double)
  - [Float](./Float)
  - [Int](./Int)
  - [Optional](./Optional)
  - [Sequence](./Sequence)
  - [String](./String)
  - [UUID](./UUID)
