---
title: JsonSerializerOptions
second_title: Aspose.Slides for C++ API Reference
description: JsonSerializerOptions class
type: docs
weight: 274
url: /system.text.json/jsonserializeroptions/
---
## JsonSerializerOptions class




```cpp
class JsonSerializerOptions : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| void [AddContext](./addcontext/)() |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IList](../../system.collections.generic/ilist/)\<[System::SharedPtr](../../system/sharedptr/)\<[Serialization::JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>\>\> [get_Converters](./get_converters/)() |  |
| **int32_t** [get_DefaultBufferSize](./get_defaultbuffersize/)() |  |
| [Serialization::JsonIgnoreCondition](../../system.text.json.serialization/jsonignorecondition/) [get_DefaultIgnoreCondition](./get_defaultignorecondition/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNamingPolicy](../jsonnamingpolicy/)\> [get_DictionaryKeyPolicy](./get_dictionarykeypolicy/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\> [get_Encoder](./get_encoder/)() |  |
| **bool** [get_IgnoreNullValues](./get_ignorenullvalues/)() |  |
| **bool** [get_IncludeFields](./get_includefields/)() |  |
| char16_t [get_IndentCharacter](./get_indentcharacter/)() |  |
| **int32_t** [get_IndentSize](./get_indentsize/)() |  |
| **bool** [get_IsReadOnly](./get_isreadonly/)() |  |
| **int32_t** [get_MaxDepth](./get_maxdepth/)() |  |
| [String](../../system/string/) [get_NewLine](./get_newline/)() |  |
| [Serialization::JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/) [get_NumberHandling](./get_numberhandling/)() |  |
| **bool** [get_PropertyNameCaseInsensitive](./get_propertynamecaseinsensitive/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNamingPolicy](../jsonnamingpolicy/)\> [get_PropertyNamingPolicy](./get_propertynamingpolicy/)() |  |
| [JsonCommentHandling](../jsoncommenthandling/) [get_ReadCommentHandling](./get_readcommenthandling/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IList](../../system.collections.generic/ilist/)\<[System::SharedPtr](../../system/sharedptr/)\<[Serialization::JsonTypeClassifierFactoryBase](../../system.text.json.serialization/jsontypeclassifierfactorybase/)\>\>\> [get_TypeClassifiers](./get_typeclassifiers/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::IJsonTypeInfoResolver](../../system.text.json.serialization.metadata/ijsontypeinforesolver/)\> [get_TypeInfoResolver](./get_typeinforesolver/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IList](../../system.collections.generic/ilist/)\<[System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::IJsonTypeInfoResolver](../../system.text.json.serialization.metadata/ijsontypeinforesolver/)\>\>\> [get_TypeInfoResolverChain](./get_typeinforesolverchain/)() |  |
| **bool** [get_WriteIndented](./get_writeindented/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| [System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonTypeInfoBase](../../system.text.json.serialization.metadata/jsontypeinfobase/)\> [GetTypeInfo](./gettypeinfo/)(const [TypeInfo](../../system/typeinfo/)&) |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonTypeInfo](../../system.text.json.serialization.metadata/jsontypeinfo/)\<T\>\> [GetTypeInfo](./gettypeinfo/)() |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
|  [JsonSerializerOptions](./jsonserializeroptions/)() |  |
|  [JsonSerializerOptions](./jsonserializeroptions/)([System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](./)\>) |  |
|  [JsonSerializerOptions](./jsonserializeroptions/)([JsonSerializerDefaults](../jsonserializerdefaults/)) |  |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| void [MakeReadOnly](./makereadonly/)() |  |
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
| void [set_DefaultBufferSize](./set_defaultbuffersize/)(**int32_t**) |  |
| void [set_DefaultIgnoreCondition](./set_defaultignorecondition/)([Serialization::JsonIgnoreCondition](../../system.text.json.serialization/jsonignorecondition/)) |  |
| void [set_DictionaryKeyPolicy](./set_dictionarykeypolicy/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNamingPolicy](../jsonnamingpolicy/)\>) |  |
| void [set_Encoder](./set_encoder/)([System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>) |  |
| void [set_IgnoreNullValues](./set_ignorenullvalues/)(**bool**) |  |
| void [set_IncludeFields](./set_includefields/)(**bool**) |  |
| void [set_IndentCharacter](./set_indentcharacter/)(char16_t) |  |
| void [set_IndentSize](./set_indentsize/)(**int32_t**) |  |
| void [set_MaxDepth](./set_maxdepth/)(**int32_t**) |  |
| void [set_NewLine](./set_newline/)([String](../../system/string/)) |  |
| void [set_NumberHandling](./set_numberhandling/)([Serialization::JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)) |  |
| void [set_PropertyNameCaseInsensitive](./set_propertynamecaseinsensitive/)(**bool**) |  |
| void [set_PropertyNamingPolicy](./set_propertynamingpolicy/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNamingPolicy](../jsonnamingpolicy/)\>) |  |
| void [set_ReadCommentHandling](./set_readcommenthandling/)([JsonCommentHandling](../jsoncommenthandling/)) |  |
| void [set_TypeInfoResolver](./set_typeinforesolver/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::IJsonTypeInfoResolver](../../system.text.json.serialization.metadata/ijsontypeinforesolver/)\>) |  |
| void [set_WriteIndented](./set_writeindented/)(**bool**) |  |
| virtual void [SetTemplateWeakPtr](../../system/object/settemplateweakptr/)(**uint32_t**) | Set n'th template argument a weak pointer (rather than shared). Allows switching pointers in containers to weak mode. |
| int [SharedCount](../../system/object/sharedcount/)() const | Gets current value of shared reference counter. |
| [Object](../../system/object/) \* [SharedRefAdded](../../system/object/sharedrefadded/)() | Increments shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| int [SharedRefRemovedSafe](../../system/object/sharedrefremovedsafe/)() | Decrements and returns shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual [String](../../system/string/) [ToString](../../system/object/tostring/)() const | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| **bool** [TryGetTypeInfo](./trygettypeinfo/)(const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonTypeInfoBase](../../system.text.json.serialization.metadata/jsontypeinfobase/)\>&) |  |
| **bool** [TryGetTypeInfo](./trygettypeinfo/)([System::SharedPtr](../../system/sharedptr/)\<[Serialization::Metadata::JsonTypeInfo](../../system.text.json.serialization.metadata/jsontypeinfo/)\<T\>\>&) |  |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)