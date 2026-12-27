---
title: JsonTypeInfo
second_title: Aspose.Slides for C++ API Reference
description: JsonTypeInfo class
type: docs
weight: 183
url: /system.text.json.serialization.metadata/jsontypeinfo/
---
## JsonTypeInfo class




```cpp
template<typename T>class JsonTypeInfo : public System::Text::Json::Serialization::Metadata::JsonTypeInfoBase
```

## Methods

| Method | Description |
| --- | --- |
| [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\> [CreateObjectInstance](../jsontypeinfobase/createobjectinstance/)() |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| const [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>& [get_Converter](../jsontypeinfobase/get_converter/)() |  |
| [Func](../../system/func/)\<T\> [get_CreateObject](./get_createobject/)() |  |
| [System::TypeInfo](../../system/typeinfo/) [get_ElementType](../jsontypeinfobase/get_elementtype/)() |  |
| [ObjectCreatorFn](../jsontypeinfobase/objectcreatorfn/) [get_FastCreateObject](../jsontypeinfobase/get_fastcreateobject/)() const |  |
| void \* [get_FastSerializeContext](./get_fastserializecontext/)() const |  |
| [FastSerializeHandlerFn](./fastserializehandlerfn/) [get_FastSerializeHandler](./get_fastserializehandler/)() const |  |
| **bool** [get_HasCreateObject](../jsontypeinfobase/get_hascreateobject/)() |  |
| **bool** [get_IsReadOnly](../jsontypeinfobase/get_isreadonly/)() |  |
| [System::TypeInfo](../../system/typeinfo/) [get_KeyType](../jsontypeinfobase/get_keytype/)() |  |
| [JsonTypeInfoKind](../jsontypeinfokind/) [get_Kind](../jsontypeinfobase/get_kind/)() |  |
| [Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\> [get_NumberHandling](../jsontypeinfobase/get_numberhandling/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnDeserialized](../jsontypeinfobase/get_ondeserialized/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnDeserializing](../jsontypeinfobase/get_ondeserializing/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnSerialized](../jsontypeinfobase/get_onserialized/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnSerializing](../jsontypeinfobase/get_onserializing/)() |  |
| const [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>& [get_Options](../jsontypeinfobase/get_options/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[IJsonTypeInfoResolver](../ijsontypeinforesolver/)\> [get_OriginatingResolver](../jsontypeinfobase/get_originatingresolver/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonPolymorphismOptions](../jsonpolymorphismoptions/)\> [get_PolymorphismOptions](../jsontypeinfobase/get_polymorphismoptions/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IList](../../system.collections.generic/ilist/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonPropertyInfoBase](../jsonpropertyinfobase/)\>\>\> [get_Properties](../jsontypeinfobase/get_properties/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T\>& [get_SerializeHandler](./get_serializehandler/)() |  |
| const [System::TypeInfo](../../system/typeinfo/)& [get_Type](../jsontypeinfobase/get_type/)() |  |
| [JsonTypeClassifier](../../system.text.json.serialization/jsontypeclassifier/) [get_TypeClassifier](../jsontypeinfobase/get_typeclassifier/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| void [InvokeOnDeserialized](../jsontypeinfobase/invokeondeserialized/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| void [InvokeOnDeserializing](../jsontypeinfobase/invokeondeserializing/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| void [InvokeOnSerialized](../jsontypeinfobase/invokeonserialized/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| void [InvokeOnSerializing](../jsontypeinfobase/invokeonserializing/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| void [InvokeSerializeHandler](./invokeserializehandler/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, const T&) |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| void [MakeReadOnly](../jsontypeinfobase/makereadonly/)() |  |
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
| void [set_CreateObject](./set_createobject/)([Func](../../system/func/)\<T\>) |  |
| void [set_CreateObject](../jsontypeinfobase/set_createobject/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_FastCreateObject](../jsontypeinfobase/set_fastcreateobject/)([ObjectCreatorFn](../jsontypeinfobase/objectcreatorfn/)) |  |
| void [set_FastOnDeserialized](../jsontypeinfobase/set_fastondeserialized/)([ObjectCallbackFn](../jsontypeinfobase/objectcallbackfn/)) |  |
| void [set_FastOnDeserializing](../jsontypeinfobase/set_fastondeserializing/)([ObjectCallbackFn](../jsontypeinfobase/objectcallbackfn/)) |  |
| void [set_FastOnSerialized](../jsontypeinfobase/set_fastonserialized/)([ObjectCallbackFn](../jsontypeinfobase/objectcallbackfn/)) |  |
| void [set_FastOnSerializing](../jsontypeinfobase/set_fastonserializing/)([ObjectCallbackFn](../jsontypeinfobase/objectcallbackfn/)) |  |
| void [set_FastSerializeHandler](./set_fastserializehandler/)([FastSerializeHandlerFn](./fastserializehandlerfn/), void \*) |  |
| void [set_NumberHandling](../jsontypeinfobase/set_numberhandling/)([Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\>) |  |
| void [set_OnDeserialized](../jsontypeinfobase/set_ondeserialized/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OnDeserializing](../jsontypeinfobase/set_ondeserializing/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OnSerialized](../jsontypeinfobase/set_onserialized/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OnSerializing](../jsontypeinfobase/set_onserializing/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OriginatingResolver](../jsontypeinfobase/set_originatingresolver/)([System::SharedPtr](../../system/sharedptr/)\<[IJsonTypeInfoResolver](../ijsontypeinforesolver/)\>) |  |
| void [set_PolymorphismOptions](../jsontypeinfobase/set_polymorphismoptions/)([System::SharedPtr](../../system/sharedptr/)\<[JsonPolymorphismOptions](../jsonpolymorphismoptions/)\>) |  |
| void [set_TypeClassifier](../jsontypeinfobase/set_typeclassifier/)([JsonTypeClassifier](../../system.text.json.serialization/jsontypeclassifier/)) |  |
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
| [FastSerializeHandlerFn](./fastserializehandlerfn/) |  |
## See Also

* Class [JsonTypeInfoBase](../jsontypeinfobase/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Slides](../../)