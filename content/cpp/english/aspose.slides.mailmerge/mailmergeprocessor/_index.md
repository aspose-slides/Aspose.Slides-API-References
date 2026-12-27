---
title: MailMergeProcessor
second_title: Aspose.Slides for C++ API Reference
description: "Performs a mail merge: fills the placeholders of a template presentation with data and creates either a single presentation with the template slides repeated for every data set, or a separate presentation for every data set."
type: docs
weight: 92
url: /aspose.slides.mailmerge/mailmergeprocessor/
---
## MailMergeProcessor class


Performs a mail merge: fills the placeholders of a template presentation with data and creates either a single presentation with the template slides repeated for every data set, or a separate presentation for every data set.

```cpp
class MailMergeProcessor : public Aspose::Slides::MailMerge::IMailMergeProcessor
```

## Methods

| Method | Description |
| --- | --- |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
|  [MailMergeProcessor](./mailmergeprocessor/)() | Initializes a new instance of the [MailMergeProcessor](./) class. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
| void [MergeToMultiplePresentations](./mergetomultiplepresentations/)([System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\>, [System::SharedPtr](../../system/sharedptr/)\<[IMailMergeDataSource](../imailmergedatasource/)\>, [MailMergedPresentationHandler](../mailmergedpresentationhandler/)) override | Creates a separate presentation for every data set of the data source, fills it with the data and passes it to the handler. See [MailMergedPresentationHandler](../mailmergedpresentationhandler/) for the rules the handler must follow. |
| void [MergeToMultiplePresentations](./mergetomultiplepresentations/)([System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\>, [System::SharedPtr](../../system/sharedptr/)\<[System::IO::Stream](../../system.io/stream/)\>, [MailMergedPresentationHandler](../mailmergedpresentationhandler/)) override | Reads the data from a stream, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [IMailMergeProcessor](../imailmergeprocessor/). See [MailMergedPresentationHandler](../mailmergedpresentationhandler/) for the rules the handler must follow. |
| void [MergeToMultiplePresentations](./mergetomultiplepresentations/)([System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\>, [System::String](../../system/string/), [MailMergedPresentationHandler](../mailmergedpresentationhandler/)) override | Reads the data from a file, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [IMailMergeProcessor](../imailmergeprocessor/). See [MailMergedPresentationHandler](../mailmergedpresentationhandler/) for the rules the handler must follow. |
| [System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\> [MergeToSinglePresentation](./mergetosinglepresentation/)([System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\>, [System::SharedPtr](../../system/sharedptr/)\<[IMailMergeDataSource](../imailmergedatasource/)\>) override | Creates a single presentation in which the slides of the template are repeated for every data set of the data source and filled with its data. |
| [System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\> [MergeToSinglePresentation](./mergetosinglepresentation/)([System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\>, [System::SharedPtr](../../system/sharedptr/)\<[System::IO::Stream](../../system.io/stream/)\>) override | Reads the data from a stream and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. The supported data formats are described in [IMailMergeProcessor](../imailmergeprocessor/). |
| [System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\> [MergeToSinglePresentation](./mergetosinglepresentation/)([System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\>, [System::String](../../system/string/)) override | Reads the data from a file and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. The supported data formats are described in [IMailMergeProcessor](../imailmergeprocessor/). |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| static **bool** [ReferenceEquals](../../system/object/referenceequals/)([ptr](../../system/object/ptr/) const&, [ptr](../../system/object/ptr/) const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, T const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, std::nullptr_t) | Reference-compares value type object with nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, std::nullptr_t) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of string and nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, [String](../../system/string/) const&) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of strings. |
| int [RemovedSharedRefs](../../system/object/removedsharedrefs/)(int) | Decreases shared reference count by specified value. |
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


**Placeholders.** A placeholder is a field name in double curly braces, for example **{{title}}**, placed in the text of the template. Placeholders are replaced on the slides, including grouped shapes and table cells, and in the speaker notes. Placeholders on layout and master slides are not replaced. [Field](../../aspose.slides/field/) names are case-insensitive. A placeholder whose field is not present in the data set is left unchanged. The inserted value takes the formatting of the first character of the placeholder. Values must not contain placeholder text: such a value may be replaced again with the value of another field.

**Template.** The template is not modified. It must contain at least one slide.

**Data.** The data is either built in code with [IMailMergeDataSource](../imailmergedatasource/) or read from a CSV, XLSX, JSON or XML file or stream. The format is detected by the content, not by the file extension. Data that is not recognized as any of these formats causes [System::NotSupportedException](../../system/notsupportedexception/). Data that is recognized but does not follow the format described below causes [System::IO::InvalidDataException](../../system.io/invaliddataexception/); its message contains the location of the error in the data. Every format must contain at least one data set.

**JSON.** The root object contains the **sets** array. Every set contains the **fields** array; every field contains the **name** and the **value** string. The optional **version** must be **"1.0"**. The optional field **type** must be **"text"**. Property names are case-sensitive; unknown properties are ignored. The data is read as UTF-8, or as UTF-16 when the data starts with a byte order mark.


```cpp
{
  "version": "1.0",
  "sets": [
    {
      "fields": [
        { "name": "title", "value": "Laptop X1" },
        { "name": "price", "value": "$999" }
      ]
    },
    {
      "fields": [
        { "name": "title", "value": "Tablet S2" },
        { "name": "price", "value": "$499" }
      ]
    }
  ]
}
```


**XML.** The root element **template** contains the **sets** element. Every **set** element contains **field** elements; every field contains the **name** and the **value** elements. An empty **value** element is an empty string. Element names are case-sensitive; unknown elements and comments are ignored. The encoding is taken from the XML declaration. Document type definitions (DTD) are not allowed.


```cpp
\<?xml version="1.0" encoding="utf-8"?\>
\<template\>
  \<sets\>
    \<set\>
      \<field\>\<name\>title\</name\>\<value\>Laptop X1\</value\>\</field\>
      \<field\>\<name\>price\</name\>\<value\>$999\</value\>\</field\>
    \</set\>
    \<set\>
      \<field\>\<name\>title\</name\>\<value\>Tablet S2\</value\>\</field\>
      \<field\>\<name\>price\</name\>\<value\>$499\</value\>\</field\>
    \</set\>
  \</sets\>
\</template\>
```


**CSV.** Values are separated by a semicolon. The first row contains the field names and ends at the first empty name. Every following row is a data set; the data ends at the first empty row. Missing values at the end of a row are empty strings; values beyond the field names are ignored. A value that contains a semicolon, a quotation mark or a line break must be enclosed in quotation marks, and a quotation mark inside it is doubled. The data is read as UTF-8, or as UTF-16 when the data starts with a byte order mark.


```cpp
title;price;description
Laptop X1;$999;"14"" display; 16 GB RAM"
Tablet S2;$499;
```


**XLSX.** The data is read from the first worksheet with the same rules as CSV: the first row contains the field names and ends at the first empty cell, every following row is a data set, and the data ends at the first empty row. An empty cell is an empty string. Numbers are converted to text with the invariant culture.
## See Also

* Class [IMailMergeProcessor](../imailmergeprocessor/)
* Namespace [Aspose::Slides::MailMerge](../)
* Library [Aspose.Slides](../../)