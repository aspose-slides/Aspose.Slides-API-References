---
title: JsonPropertyInfoValues
second_title: Aspose.Slides for C++ API Reference
description: JsonPropertyInfoValues class
type: docs
weight: 170
url: /system.text.json.serialization.metadata/jsonpropertyinfovalues/
---
## JsonPropertyInfoValues class




```cpp
template<typename T>class JsonPropertyInfoValues : public System::Object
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
| [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\> [get_Converter](./get_converter/)() |  |
| [TypeInfo](../../system/typeinfo/) [get_DeclaringType](./get_declaringtype/)() |  |
| [GetterFn](./getterfn/) [get_FastGetter](./get_fastgetter/)() const |  |
| [SetterFn](./setterfn/) [get_FastSetter](./get_fastsetter/)() const |  |
| [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\> [get_Getter](./get_getter/)() |  |
| **bool** [get_HasJsonInclude](./get_hasjsoninclude/)() |  |
| [Nullable](../../system/nullable/)\<[JsonIgnoreCondition](../../system.text.json.serialization/jsonignorecondition/)\> [get_IgnoreCondition](./get_ignorecondition/)() |  |
| **bool** [get_IsExtensionData](./get_isextensiondata/)() |  |
| **bool** [get_IsProperty](./get_isproperty/)() |  |
| **bool** [get_IsPublic](./get_ispublic/)() |  |
| **bool** [get_IsVirtual](./get_isvirtual/)() |  |
| [String](../../system/string/) [get_JsonPropertyName](./get_jsonpropertyname/)() |  |
| [Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\> [get_NumberHandling](./get_numberhandling/)() |  |
| [String](../../system/string/) [get_PropertyName](./get_propertyname/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonTypeInfoBase](../jsontypeinfobase/)\> [get_PropertyTypeInfo](./get_propertytypeinfo/)() |  |
| [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\> [get_Setter](./get_setter/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| void [init_Converter](./init_converter/)([System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>) |  |
| void [init_DeclaringType](./init_declaringtype/)([TypeInfo](../../system/typeinfo/)) |  |
| void [init_Getter](./init_getter/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>) |  |
| void [init_GetterFast](./init_getterfast/)([GetterFn](./getterfn/)) |  |
| void [init_HasJsonInclude](./init_hasjsoninclude/)(**bool**) |  |
| void [init_IgnoreCondition](./init_ignorecondition/)([Nullable](../../system/nullable/)\<[JsonIgnoreCondition](../../system.text.json.serialization/jsonignorecondition/)\>) |  |
| void [init_IsExtensionData](./init_isextensiondata/)(**bool**) |  |
| void [init_IsProperty](./init_isproperty/)(**bool**) |  |
| void [init_IsPublic](./init_ispublic/)(**bool**) |  |
| void [init_IsVirtual](./init_isvirtual/)(**bool**) |  |
| void [init_JsonPropertyName](./init_jsonpropertyname/)([String](../../system/string/)) |  |
| void [init_NumberHandling](./init_numberhandling/)([Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\>) |  |
| void [init_PropertyName](./init_propertyname/)([String](../../system/string/)) |  |
| void [init_PropertyTypeInfo](./init_propertytypeinfo/)([System::SharedPtr](../../system/sharedptr/)\<[JsonTypeInfoBase](../jsontypeinfobase/)\>) |  |
| void [init_Setter](./init_setter/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>) |  |
| void [init_SetterFast](./init_setterfast/)([SetterFn](./setterfn/)) |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
|  [JsonPropertyInfoValues](./jsonpropertyinfovalues/)(**bool**, **bool**, **bool**, [TypeInfo](../../system/typeinfo/), [System::SharedPtr](../../system/sharedptr/)\<[JsonTypeInfoBase](../jsontypeinfobase/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>, [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>, [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, T\>, [Nullable](../../system/nullable/)\<[JsonIgnoreCondition](../../system.text.json.serialization/jsonignorecondition/)\>, **bool**, **bool**, [Nullable](../../system/nullable/)\<[JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\>, [String](../../system/string/), [String](../../system/string/)) |  |
|  [JsonPropertyInfoValues](./jsonpropertyinfovalues/)() |  |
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
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Slides](../../)