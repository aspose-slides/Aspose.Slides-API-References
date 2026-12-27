---
title: JsonPropertyInfoBase
second_title: Aspose.Slides for C++ API Reference
description: JsonPropertyInfoBase class
type: docs
weight: 157
url: /system.text.json.serialization.metadata/jsonpropertyinfobase/
---
## JsonPropertyInfoBase class




```cpp
class JsonPropertyInfoBase : public System::Object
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
| [System::SharedPtr](../../system/sharedptr/)\<[JsonParameterInfoBase](../jsonparameterinfobase/)\> [get_AssociatedParameter](./get_associatedparameter/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\> [get_CustomConverter](./get_customconverter/)() |  |
| const [TypeInfo](../../system/typeinfo/)& [get_DeclaringType](./get_declaringtype/)() |  |
| const [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_Get](./get_get/)() |  |
| **bool** [get_IsExtensionData](./get_isextensiondata/)() |  |
| **bool** [get_IsGetNullable](./get_isgetnullable/)() |  |
| **bool** [get_IsRequired](./get_isrequired/)() |  |
| **bool** [get_IsSetNullable](./get_issetnullable/)() |  |
| [String](../../system/string/) [get_Name](./get_name/)() |  |
| [Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\> [get_NumberHandling](./get_numberhandling/)() |  |
| const [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>& [get_Options](./get_options/)() |  |
| **int32_t** [get_Order](./get_order/)() |  |
| const [TypeInfo](../../system/typeinfo/)& [get_PropertyType](./get_propertytype/)() |  |
| const [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>& [get_Set](./get_set/)() |  |
| const [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, **bool**\>& [get_ShouldSerialize](./get_shouldserialize/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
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
| void [set_CustomConverter](./set_customconverter/)([System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>) |  |
| void [set_Get](./set_get/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_IsExtensionData](./set_isextensiondata/)(**bool**) |  |
| void [set_IsGetNullable](./set_isgetnullable/)(**bool**) |  |
| void [set_IsRequired](./set_isrequired/)(**bool**) |  |
| void [set_IsSetNullable](./set_issetnullable/)(**bool**) |  |
| void [set_Name](./set_name/)([String](../../system/string/)) |  |
| void [set_NumberHandling](./set_numberhandling/)([Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\>) |  |
| void [set_Order](./set_order/)(**int32_t**) |  |
| void [set_Set](./set_set/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>) |  |
| void [set_ShouldSerialize](./set_shouldserialize/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, **bool**\>) |  |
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
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Slides](../../)