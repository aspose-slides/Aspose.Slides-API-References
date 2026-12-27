---
title: JsonTypeInfoBase
second_title: Aspose.Slides for C++ API Reference
description: JsonTypeInfoBase class
type: docs
weight: 196
url: /system.text.json.serialization.metadata/jsontypeinfobase/
---
## JsonTypeInfoBase class




```cpp
class JsonTypeInfoBase : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\> [CreateObjectInstance](./createobjectinstance/)() |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| const [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>& [get_Converter](./get_converter/)() |  |
| const [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_CreateObject](./get_createobject/)() |  |
| [System::TypeInfo](../../system/typeinfo/) [get_ElementType](./get_elementtype/)() |  |
| [ObjectCreatorFn](./objectcreatorfn/) [get_FastCreateObject](./get_fastcreateobject/)() const |  |
| **bool** [get_HasCreateObject](./get_hascreateobject/)() |  |
| **bool** [get_IsReadOnly](./get_isreadonly/)() |  |
| [System::TypeInfo](../../system/typeinfo/) [get_KeyType](./get_keytype/)() |  |
| [JsonTypeInfoKind](../jsontypeinfokind/) [get_Kind](./get_kind/)() |  |
| [Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\> [get_NumberHandling](./get_numberhandling/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnDeserialized](./get_ondeserialized/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnDeserializing](./get_ondeserializing/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnSerialized](./get_onserialized/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_OnSerializing](./get_onserializing/)() |  |
| const [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>& [get_Options](./get_options/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[IJsonTypeInfoResolver](../ijsontypeinforesolver/)\> [get_OriginatingResolver](./get_originatingresolver/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonPolymorphismOptions](../jsonpolymorphismoptions/)\> [get_PolymorphismOptions](./get_polymorphismoptions/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IList](../../system.collections.generic/ilist/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonPropertyInfoBase](../jsonpropertyinfobase/)\>\>\> [get_Properties](./get_properties/)() |  |
| const [System::TypeInfo](../../system/typeinfo/)& [get_Type](./get_type/)() |  |
| [JsonTypeClassifier](../../system.text.json.serialization/jsontypeclassifier/) [get_TypeClassifier](./get_typeclassifier/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| void [InvokeOnDeserialized](./invokeondeserialized/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| void [InvokeOnDeserializing](./invokeondeserializing/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| void [InvokeOnSerialized](./invokeonserialized/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| void [InvokeOnSerializing](./invokeonserializing/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>) |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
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
| void [set_CreateObject](./set_createobject/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_FastCreateObject](./set_fastcreateobject/)([ObjectCreatorFn](./objectcreatorfn/)) |  |
| void [set_FastOnDeserialized](./set_fastondeserialized/)([ObjectCallbackFn](./objectcallbackfn/)) |  |
| void [set_FastOnDeserializing](./set_fastondeserializing/)([ObjectCallbackFn](./objectcallbackfn/)) |  |
| void [set_FastOnSerialized](./set_fastonserialized/)([ObjectCallbackFn](./objectcallbackfn/)) |  |
| void [set_FastOnSerializing](./set_fastonserializing/)([ObjectCallbackFn](./objectcallbackfn/)) |  |
| void [set_NumberHandling](./set_numberhandling/)([Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\>) |  |
| void [set_OnDeserialized](./set_ondeserialized/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OnDeserializing](./set_ondeserializing/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OnSerialized](./set_onserialized/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OnSerializing](./set_onserializing/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_OriginatingResolver](./set_originatingresolver/)([System::SharedPtr](../../system/sharedptr/)\<[IJsonTypeInfoResolver](../ijsontypeinforesolver/)\>) |  |
| void [set_PolymorphismOptions](./set_polymorphismoptions/)([System::SharedPtr](../../system/sharedptr/)\<[JsonPolymorphismOptions](../jsonpolymorphismoptions/)\>) |  |
| void [set_TypeClassifier](./set_typeclassifier/)([JsonTypeClassifier](../../system.text.json.serialization/jsontypeclassifier/)) |  |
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
## Typedefs

| Typedef | Description |
| --- | --- |
| [ObjectCreatorFn](./objectcreatorfn/) |  |
| [ObjectCallbackFn](./objectcallbackfn/) |  |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Slides](../../)