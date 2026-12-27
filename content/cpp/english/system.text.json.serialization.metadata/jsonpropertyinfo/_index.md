---
title: JsonPropertyInfo
second_title: Aspose.Slides for C++ API Reference
description: JsonPropertyInfo class
type: docs
weight: 144
url: /system.text.json.serialization.metadata/jsonpropertyinfo/
---
## JsonPropertyInfo class




```cpp
template<typename T>class JsonPropertyInfo : public System::Text::Json::Serialization::Metadata::JsonPropertyInfoBase
```

## Methods

| Method | Description |
| --- | --- |
| void [AddJsonParameterInfo](./addjsonparameterinfo/)([System::SharedPtr](../../system/sharedptr/)\<[JsonParameterInfoValues](../jsonparameterinfovalues/)\>) override |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonParameterInfoBase](../jsonparameterinfobase/)\> [get_AssociatedParameter](../jsonpropertyinfobase/get_associatedparameter/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\> [get_CustomConverter](../jsonpropertyinfobase/get_customconverter/)() |  |
| const [TypeInfo](../../system/typeinfo/)& [get_DeclaringType](../jsonpropertyinfobase/get_declaringtype/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\> [get_DefaultValue](./get_defaultvalue/)() override |  |
| const [System::SharedPtr](../../system/sharedptr/)\<[JsonConverter](../../system.text.json.serialization/jsonconverter/)\<T\>\>& [get_EffectiveConverter](./get_effectiveconverter/)() |  |
| [GetterFn](./getterfn/) [get_FastGetter](./get_fastgetter/)() const |  |
| [SetterFn](./setterfn/) [get_FastSetter](./get_fastsetter/)() const |  |
| [ShouldSerializeFn](./shouldserializefn/) [get_FastShouldSerialize](./get_fastshouldserialize/)() const |  |
| const [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>& [get_Get](./get_get/)() |  |
| **bool** [get_IsExtensionData](../jsonpropertyinfobase/get_isextensiondata/)() |  |
| **bool** [get_IsGetNullable](../jsonpropertyinfobase/get_isgetnullable/)() |  |
| **bool** [get_IsRequired](../jsonpropertyinfobase/get_isrequired/)() |  |
| **bool** [get_IsSetNullable](../jsonpropertyinfobase/get_issetnullable/)() |  |
| [String](../../system/string/) [get_Name](../jsonpropertyinfobase/get_name/)() |  |
| [Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\> [get_NumberHandling](../jsonpropertyinfobase/get_numberhandling/)() |  |
| const [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>& [get_Options](../jsonpropertyinfobase/get_options/)() |  |
| **int32_t** [get_Order](../jsonpropertyinfobase/get_order/)() |  |
| const [TypeInfo](../../system/typeinfo/)& [get_PropertyType](../jsonpropertyinfobase/get_propertytype/)() |  |
| **bool** [get_PropertyTypeCanBeNull](./get_propertytypecanbenull/)() override |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>& [get_Set](./get_set/)() |  |
| const [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T, **bool**\>& [get_ShouldSerialize](./get_shouldserialize/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| **bool** [GetMemberAndWriteJson](./getmemberandwritejson/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [WriteStack](../../system.text.json/writestack/)&, [System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>) override |  |
| **bool** [GetMemberAndWriteJsonExtensionData](./getmemberandwritejsonextensiondata/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [WriteStack](../../system.text.json/writestack/)&, [System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>) override |  |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\> [GetValueAsObject](./getvalueasobject/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) override |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
|  [JsonPropertyInfo](./jsonpropertyinfo/)(const [TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[System::Text::Json::Serialization::Metadata::JsonTypeInfoBase](../jsontypeinfobase/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) |  |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| **bool** [ReadJsonAndSetMember](./readjsonandsetmember/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [ReadStack](../../system.text.json/readstack/)&, [Utf8JsonReader](../../system.text.json/utf8jsonreader/)&) override |  |
| **bool** [ReadJsonAsObject](./readjsonasobject/)([ReadStack](../../system.text.json/readstack/)&, [Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>&) override |  |
| static **bool** [ReferenceEquals](../../system/object/referenceequals/)([ptr](../../system/object/ptr/) const&, [ptr](../../system/object/ptr/) const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, T const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../../system/object/referenceequals/)(T const&, std::nullptr_t) | Reference-compares value type object with nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, std::nullptr_t) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of string and nullptr. |
| **bool** [ReferenceEquals](../../system/object/referenceequals/)([String](../../system/string/) const&, [String](../../system/string/) const&) | Specialization of [Object::ReferenceEquals](../../system/object/referenceequals/) for case of strings. |
| int [RemovedSharedRefs](../../system/object/removedsharedrefs/)(int) | Decreases shared reference count by specified value. |
| void [set_CustomConverter](../jsonpropertyinfobase/set_customconverter/)([System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>) |  |
| void [set_Get](./set_get/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>) |  |
| void [set_Get](../jsonpropertyinfobase/set_get/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_GetFast](./set_getfast/)([GetterFn](./getterfn/)) |  |
| void [set_IsExtensionData](../jsonpropertyinfobase/set_isextensiondata/)(**bool**) |  |
| void [set_IsGetNullable](../jsonpropertyinfobase/set_isgetnullable/)(**bool**) |  |
| void [set_IsRequired](../jsonpropertyinfobase/set_isrequired/)(**bool**) |  |
| void [set_IsSetNullable](../jsonpropertyinfobase/set_issetnullable/)(**bool**) |  |
| void [set_Name](../jsonpropertyinfobase/set_name/)([String](../../system/string/)) |  |
| void [set_NumberHandling](../jsonpropertyinfobase/set_numberhandling/)([Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\>) |  |
| void [set_Order](../jsonpropertyinfobase/set_order/)(**int32_t**) |  |
| void [set_Set](./set_set/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>) |  |
| void [set_Set](../jsonpropertyinfobase/set_set/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_SetFast](./set_setfast/)([SetterFn](./setterfn/)) |  |
| void [set_ShouldSerialize](./set_shouldserialize/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T, **bool**\>) |  |
| void [set_ShouldSerialize](../jsonpropertyinfobase/set_shouldserialize/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, **bool**\>) |  |
| void [set_ShouldSerializeFast](./set_shouldserializefast/)([ShouldSerializeFn](./shouldserializefn/)) |  |
| void [SetTemplateWeakPtr](./settemplateweakptr/)(**uint32_t**) override | Set n'th template argument a weak pointer (rather than shared). Allows switching pointers in containers to weak mode. |
| int [SharedCount](../../system/object/sharedcount/)() const | Gets current value of shared reference counter. |
| [Object](../../system/object/) \* [SharedRefAdded](../../system/object/sharedrefadded/)() | Increments shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| int [SharedRefRemovedSafe](../../system/object/sharedrefremovedsafe/)() | Decrements and returns shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual [String](../../system/string/) [ToString](../../system/object/tostring/)() const | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [GetterFn](./getterfn/) |  |
| [SetterFn](./setterfn/) |  |
| [ShouldSerializeFn](./shouldserializefn/) |  |
## See Also

* Class [JsonPropertyInfoBase](../jsonpropertyinfobase/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Slides](../../)