---
title: ChartPortionFormat
second_title: Aspose.Slides for C++ API Reference
description: This class contains the chart portion formatting properties used in charts. Unlike IPortionFormatEffectiveData, all properties of this class are writeable.
type: docs
weight: 274
url: /aspose.slides.charts/chartportionformat/
---
## ChartPortionFormat class


This class contains the chart portion formatting properties used in charts. Unlike [IPortionFormatEffectiveData](../../aspose.slides/iportionformateffectivedata/), all properties of this class are writeable.

```cpp
class ChartPortionFormat : public Aspose::Slides::BasePortionFormat,
                           public Aspose::Slides::Charts::IChartPortionFormat
```

## Methods

| Method | Description |
| --- | --- |
| **bool** [Equals](../../aspose.slides/pviobject/equals/)([System::SharedPtr](../../system/sharedptr/)\<[System::Object](../../system/object/)\>) override | Compares with specified object. |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| [System::String](../../system/string/) [get_AlternativeLanguageId](../../aspose.slides/baseportionformat/get_alternativelanguageid/)() override | Returns the Id of an alternative language. Read [System::String](../../system/string/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\> [get_ComplexScriptFont](../../aspose.slides/baseportionformat/get_complexscriptfont/)() override | Returns the complex script font info. Null means font is undefined and should be inherited from the Master. Read [IFontData](../../aspose.slides/ifontdata/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\> [get_EastAsianFont](../../aspose.slides/baseportionformat/get_eastasianfont/)() override | Returns the East Asian font info. Null means font is undefined and should be inherited from the Master. Read [IFontData](../../aspose.slides/ifontdata/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IEffectFormat](../../aspose.slides/ieffectformat/)\> [get_EffectFormat](../../aspose.slides/baseportionformat/get_effectformat/)() override | Returns the text [EffectFormat](../../aspose.slides/effectformat/) properties. No inheritance applied. Read-only [IEffectFormat](../../aspose.slides/ieffectformat/). |
| **float** [get_Escapement](../../aspose.slides/baseportionformat/get_escapement/)() override | Returns the superscript or subscript text. Value from -100% (subscript) to 100% (superscript). **float.NaN** means value is undefined and should be inherited from the Master. Read **float**. |
| [System::SharedPtr](../../system/sharedptr/)\<[IFillFormat](../../aspose.slides/ifillformat/)\> [get_FillFormat](../../aspose.slides/baseportionformat/get_fillformat/)() override | Returns the text [FillFormat](../../aspose.slides/fillformat/) properties. No inheritance applied. Read-only [IFillFormat](../../aspose.slides/ifillformat/). |
| [NullableBool](../../aspose.slides/nullablebool/) [get_FontBold](../../aspose.slides/baseportionformat/get_fontbold/)() override | Determines whether the font is bold. No inheritance applied. Read [NullableBool](../../aspose.slides/nullablebool/). |
| **float** [get_FontHeight](../../aspose.slides/baseportionformat/get_fontheight/)() override | Returns the font height of a portion. **float.NaN** means height is undefined and should be inherited from the Master. Read **float**. |
| [NullableBool](../../aspose.slides/nullablebool/) [get_FontItalic](../../aspose.slides/baseportionformat/get_fontitalic/)() override | Determines whether the font is itallic. No inheritance applied. Read [NullableBool](../../aspose.slides/nullablebool/). |
| [TextUnderlineType](../../aspose.slides/textunderlinetype/) [get_FontUnderline](../../aspose.slides/baseportionformat/get_fontunderline/)() override | Returns the text underline type. No inheritance applied. Read [TextUnderlineType](../../aspose.slides/textunderlinetype/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IColorFormat](../../aspose.slides/icolorformat/)\> [get_HighlightColor](../../aspose.slides/baseportionformat/get_highlightcolor/)() override | Returns the color used to highlight a text. No inheritance applied. Read-only [IColorFormat](../../aspose.slides/icolorformat/). |
| [NullableBool](../../aspose.slides/nullablebool/) [get_IsHardUnderlineFill](../../aspose.slides/baseportionformat/get_ishardunderlinefill/)() override | Determines whether the underline style has own [FillFormat](../../aspose.slides/fillformat/) properties or inherits it from the [FillFormat](../../aspose.slides/fillformat/) properties of the text. Read [NullableBool](../../aspose.slides/nullablebool/). |
| [NullableBool](../../aspose.slides/nullablebool/) [get_IsHardUnderlineLine](../../aspose.slides/baseportionformat/get_ishardunderlineline/)() override | Determines whether the underline style has own [LineFormat](../../aspose.slides/lineformat/) properties or inherits it from the [LineFormat](../../aspose.slides/lineformat/) properties of the text. Read [NullableBool](../../aspose.slides/nullablebool/). |
| **float** [get_KerningMinimalSize](../../aspose.slides/baseportionformat/get_kerningminimalsize/)() override | Returns the minimal font size, for which kerning should be switched on. **float.NaN** means value is undefined and should be inherited from the Master. Read **float**. |
| [NullableBool](../../aspose.slides/nullablebool/) [get_Kumimoji](../../aspose.slides/baseportionformat/get_kumimoji/)() override | Determines whether the numbers should ignore text eastern language-specific vertical text layout. No inheritance applied. Read [NullableBool](../../aspose.slides/nullablebool/). |
| [System::String](../../system/string/) [get_LanguageId](../../aspose.slides/baseportionformat/get_languageid/)() override | Returns the Id of a proofing language. Used for checking spelling and grammar. Read [System::String](../../system/string/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\> [get_LatinFont](../../aspose.slides/baseportionformat/get_latinfont/)() override | Returns the Latin font info. Null means font is undefined and should be inherited from the Master. Read [IFontData](../../aspose.slides/ifontdata/). |
| [System::SharedPtr](../../system/sharedptr/)\<[ILineFormat](../../aspose.slides/ilineformat/)\> [get_LineFormat](../../aspose.slides/baseportionformat/get_lineformat/)() override | Returns the [LineFormat](../../aspose.slides/lineformat/) properties for text outlining. No inheritance applied. Read-only [ILineFormat](../../aspose.slides/ilineformat/). |
| [NullableBool](../../aspose.slides/nullablebool/) [get_NormaliseHeight](../../aspose.slides/baseportionformat/get_normaliseheight/)() override | Determines whether the height of a text should be normalized. No inheritance applied. Read [NullableBool](../../aspose.slides/nullablebool/). |
| virtual ASPOSE_SLIDES_LOCAL_API [System::SharedPtr](../../system/sharedptr/)\<[IDOMObject](../../aspose.slides/idomobject/)\> [get_Parent_Immediate](../../aspose.slides/idomobject/get_parent_immediate/)() |  |
| virtual ASPOSE_SLIDES_LOCAL_API [System::SharedPtr](../../system/sharedptr/)\<[IPresentationComponent](../../aspose.slides/ipresentationcomponent/)\> [get_Parent_IPresentationComponent](../../aspose.slides/ipviobject/get_parent_ipresentationcomponent/)() |  |
| [NullableBool](../../aspose.slides/nullablebool/) [get_ProofDisabled](../../aspose.slides/baseportionformat/get_proofdisabled/)() override | Determines whether the text shouldn't be proofed. No inheritance applied. Read [NullableBool](../../aspose.slides/nullablebool/). |
| **float** [get_Spacing](../../aspose.slides/baseportionformat/get_spacing/)() override | Returns the intercharacter spacing increment. **float.NaN** means value is undefined and should be inherited from the Master. Read **float**. |
| **bool** [get_SpellCheck](../../aspose.slides/baseportionformat/get_spellcheck/)() override | Gets a value indicating whether spell checking is enabled for the text portion. When this property is set to false, spelling checks for text elements are suppressed. When set to true, spell checking is allowed. Default value is **false**. |
| [TextStrikethroughType](../../aspose.slides/textstrikethroughtype/) [get_StrikethroughType](../../aspose.slides/baseportionformat/get_strikethroughtype/)() override | Returns the strikethrough type of a text. No inheritance applied. Read [TextStrikethroughType](../../aspose.slides/textstrikethroughtype/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\> [get_SymbolFont](../../aspose.slides/baseportionformat/get_symbolfont/)() override | Returns the symbolic font info. Null means font is undefined and should be inherited from the Master. Read [IFontData](../../aspose.slides/ifontdata/). |
| [Aspose::Slides::TextCapType](../../aspose.slides/textcaptype/) [get_TextCapType](../../aspose.slides/baseportionformat/get_textcaptype/)() override | Returns the type of text capitalization. No inheritance applied. Read [Aspose::Slides::TextCapType](../../aspose.slides/textcaptype/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IFillFormat](../../aspose.slides/ifillformat/)\> [get_UnderlineFillFormat](../../aspose.slides/baseportionformat/get_underlinefillformat/)() override | Returns the underline line [FillFormat](../../aspose.slides/fillformat/) properties. No inheritance applied. Read-only [IFillFormat](../../aspose.slides/ifillformat/). |
| [System::SharedPtr](../../system/sharedptr/)\<[ILineFormat](../../aspose.slides/ilineformat/)\> [get_UnderlineLineFormat](../../aspose.slides/baseportionformat/get_underlinelineformat/)() override | Returns the [LineFormat](../../aspose.slides/lineformat/) properties used to outline underline line. No inheritance applied. Read-only [ILineFormat](../../aspose.slides/ilineformat/). |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| **int32_t** [GetHashCode](../../aspose.slides/pviobject/gethashcode/)() const override | Returns hash code. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| static **bool** [ReferenceEquals](../../system/object/referenceequals/)([ptr](../../system/object/ptr/) const&, [ptr](../../system/object/ptr/) const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, T const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, std::nullptr_t) | Reference-compares value type object with nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, std::nullptr_t) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of string and nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, [String](../../system/string/) const&) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of strings. |
| int [RemovedSharedRefs](../../system/object/removedsharedrefs/)(int) | Decreases shared reference count by specified value. |
| void [set_AlternativeLanguageId](../../aspose.slides/baseportionformat/set_alternativelanguageid/)([System::String](../../system/string/)) override | Sets the Id of an alternative language. Write [System::String](../../system/string/). |
| void [set_ComplexScriptFont](../../aspose.slides/baseportionformat/set_complexscriptfont/)([System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\>) override | Sets the complex script font info. Null means font is undefined and should be inherited from the Master. Write [IFontData](../../aspose.slides/ifontdata/). |
| void [set_EastAsianFont](../../aspose.slides/baseportionformat/set_eastasianfont/)([System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\>) override | Sets the East Asian font info. Null means font is undefined and should be inherited from the Master. Write [IFontData](../../aspose.slides/ifontdata/). |
| void [set_Escapement](../../aspose.slides/baseportionformat/set_escapement/)(**float**) override | Sets the superscript or subscript text. Value from -100% (subscript) to 100% (superscript). **float.NaN** means value is undefined and should be inherited from the Master. Write **float**. |
| void [set_FontBold](../../aspose.slides/baseportionformat/set_fontbold/)([NullableBool](../../aspose.slides/nullablebool/)) override | Determines whether the font is bold. No inheritance applied. Write [NullableBool](../../aspose.slides/nullablebool/). |
| void [set_FontHeight](../../aspose.slides/baseportionformat/set_fontheight/)(**float**) override | Sets the font height of a portion. **float.NaN** means height is undefined and should be inherited from the Master. Write **float**. |
| void [set_FontItalic](../../aspose.slides/baseportionformat/set_fontitalic/)([NullableBool](../../aspose.slides/nullablebool/)) override | Determines whether the font is itallic. No inheritance applied. Write [NullableBool](../../aspose.slides/nullablebool/). |
| void [set_FontUnderline](../../aspose.slides/baseportionformat/set_fontunderline/)([TextUnderlineType](../../aspose.slides/textunderlinetype/)) override | Sets the text underline type. No inheritance applied. Write [TextUnderlineType](../../aspose.slides/textunderlinetype/). |
| void [set_IsHardUnderlineFill](../../aspose.slides/baseportionformat/set_ishardunderlinefill/)([NullableBool](../../aspose.slides/nullablebool/)) override | Determines whether the underline style has own [FillFormat](../../aspose.slides/fillformat/) properties or inherits it from the [FillFormat](../../aspose.slides/fillformat/) properties of the text. Write [NullableBool](../../aspose.slides/nullablebool/). |
| void [set_IsHardUnderlineLine](../../aspose.slides/baseportionformat/set_ishardunderlineline/)([NullableBool](../../aspose.slides/nullablebool/)) override | Determines whether the underline style has own [LineFormat](../../aspose.slides/lineformat/) properties or inherits it from the [LineFormat](../../aspose.slides/lineformat/) properties of the text. Write [NullableBool](../../aspose.slides/nullablebool/). |
| void [set_KerningMinimalSize](../../aspose.slides/baseportionformat/set_kerningminimalsize/)(**float**) override | Sets the minimal font size, for which kerning should be switched on. **float.NaN** means value is undefined and should be inherited from the Master. Write **float**. |
| void [set_Kumimoji](../../aspose.slides/baseportionformat/set_kumimoji/)([NullableBool](../../aspose.slides/nullablebool/)) override | Determines whether the numbers should ignore text eastern language-specific vertical text layout. No inheritance applied. Write [NullableBool](../../aspose.slides/nullablebool/). |
| void [set_LanguageId](../../aspose.slides/baseportionformat/set_languageid/)([System::String](../../system/string/)) override | Sets the Id of a proofing language. Used for checking spelling and grammar. Write [System::String](../../system/string/). |
| void [set_LatinFont](../../aspose.slides/baseportionformat/set_latinfont/)([System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\>) override | Sets the Latin font info. Null means font is undefined and should be inherited from the Master. Write [IFontData](../../aspose.slides/ifontdata/). |
| void [set_NormaliseHeight](../../aspose.slides/baseportionformat/set_normaliseheight/)([NullableBool](../../aspose.slides/nullablebool/)) override | Determines whether the height of a text should be normalized. No inheritance applied. Write [NullableBool](../../aspose.slides/nullablebool/). |
| void [set_ProofDisabled](../../aspose.slides/baseportionformat/set_proofdisabled/)([NullableBool](../../aspose.slides/nullablebool/)) override | Determines whether the text shouldn't be proofed. No inheritance applied. Write [NullableBool](../../aspose.slides/nullablebool/). |
| void [set_Spacing](../../aspose.slides/baseportionformat/set_spacing/)(**float**) override | Sets the intercharacter spacing increment. **float.NaN** means value is undefined and should be inherited from the Master. Write **float**. |
| void [set_SpellCheck](../../aspose.slides/baseportionformat/set_spellcheck/)(**bool**) override | Sets a value indicating whether spell checking is enabled for the text portion. When this property is set to false, spelling checks for text elements are suppressed. When set to true, spell checking is allowed. Default value is **false**. |
| void [set_StrikethroughType](../../aspose.slides/baseportionformat/set_strikethroughtype/)([TextStrikethroughType](../../aspose.slides/textstrikethroughtype/)) override | Sets the strikethrough type of a text. No inheritance applied. Write [TextStrikethroughType](../../aspose.slides/textstrikethroughtype/). |
| void [set_SymbolFont](../../aspose.slides/baseportionformat/set_symbolfont/)([System::SharedPtr](../../system/sharedptr/)\<[IFontData](../../aspose.slides/ifontdata/)\>) override | Sets the symbolic font info. Null means font is undefined and should be inherited from the Master. Write [IFontData](../../aspose.slides/ifontdata/). |
| void [set_TextCapType](../../aspose.slides/baseportionformat/set_textcaptype/)([Aspose::Slides::TextCapType](../../aspose.slides/textcaptype/)) override | Sets the type of text capitalization. No inheritance applied. Write [Aspose::Slides::TextCapType](../../aspose.slides/textcaptype/). |
| virtual void [SetTemplateWeakPtr](../../system/object/settemplateweakptr/)(**uint32_t**) | Set n'th template argument a weak pointer (rather than shared). Allows switching pointers in containers to weak mode. |
| int [SharedCount](../../system/object/sharedcount/)() const | Gets current value of shared reference counter. |
| [Object](../../system/object/) \* [SharedRefAdded](../../system/object/sharedrefadded/)() | Increments shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| int [SharedRefRemovedSafe](../../system/object/sharedrefremovedsafe/)() | Decrements and returns shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual [String](../../system/string/) [ToString](../../system/object/tostring/)() const | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## Remarks


This class is used to return and manipulate text portion formatting properties defined for the particular portion. This means that no inheritance is applied when getting values so for the majority of cases you will get values meaning "undefined".

In order to get the effective formatting parameter values including inherited you need to use [PortionFormat::GetEffective](../../aspose.slides/portionformat/geteffective/) method which returns a [IPortionFormatEffectiveData](../../aspose.slides/iportionformateffectivedata/) instance.
## See Also

* Class [BasePortionFormat](../../aspose.slides/baseportionformat/)
* Class [IChartPortionFormat](../ichartportionformat/)
* Namespace [Aspose::Slides::Charts](../)
* Library [Aspose.Slides](../../)