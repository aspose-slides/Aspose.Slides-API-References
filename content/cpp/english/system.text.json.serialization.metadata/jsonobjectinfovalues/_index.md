---
title: JsonObjectInfoValues
second_title: Aspose.Slides for C++ API Reference
description: JsonObjectInfoValues class
type: docs
weight: 79
url: /system.text.json.serialization.metadata/jsonobjectinfovalues/
---
## JsonObjectInfoValues class




```cpp
template<typename T>class JsonObjectInfoValues : public System::Object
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
| [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonParameterInfoValues](../jsonparameterinfovalues/)\>\>\>\> [get_ConstructorParameterMetadataInitializer](./get_constructorparametermetadatainitializer/)() |  |
| [ObjectCreatorFn](./objectcreatorfn/) [get_FastObjectCreator](./get_fastobjectcreator/)() const |  |
| [PropertyMetadataInitializerFn](./propertymetadatainitializerfn/) [get_FastPropertyMetadataInitializer](./get_fastpropertymetadatainitializer/)() const |  |
| void \* [get_FastSerializeContext](./get_fastserializecontext/)() const |  |
| [SerializeHandlerFn](./serializehandlerfn/) [get_FastSerializeHandler](./get_fastserializehandler/)() const |  |
| [JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/) [get_NumberHandling](./get_numberhandling/)() |  |
| [Func](../../system/func/)\<T\> [get_ObjectCreator](./get_objectcreator/)() |  |
| [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>\>, T\> [get_ObjectWithParameterizedConstructorCreator](./get_objectwithparameterizedconstructorcreator/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonPolymorphismOptions](../jsonpolymorphismoptions/)\> [get_PolymorphismOptions](./get_polymorphismoptions/)() |  |
| [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerContext](../../system.text.json.serialization/jsonserializercontext/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonPropertyInfoBase](../jsonpropertyinfobase/)\>\>\>\> [get_PropertyMetadataInitializer](./get_propertymetadatainitializer/)() |  |
| [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T\> [get_SerializeHandler](./get_serializehandler/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonTypeClassifierFactoryBase](../../system.text.json.serialization/jsontypeclassifierfactorybase/)\> [get_TypeClassifierFactory](./get_typeclassifierfactory/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| void [init_ConstructorParameterMetadataInitializer](./init_constructorparametermetadatainitializer/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonParameterInfoValues](../jsonparameterinfovalues/)\>\>\>\>) |  |
| void [init_NumberHandling](./init_numberhandling/)([JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)) |  |
| void [init_ObjectCreator](./init_objectcreator/)([Func](../../system/func/)\<T\>) |  |
| void [init_ObjectCreatorFast](./init_objectcreatorfast/)([ObjectCreatorFn](./objectcreatorfn/)) |  |
| void [init_ObjectWithParameterizedConstructorCreator](./init_objectwithparameterizedconstructorcreator/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>\>, T\>) |  |
| void [init_PolymorphismOptions](./init_polymorphismoptions/)([System::SharedPtr](../../system/sharedptr/)\<[JsonPolymorphismOptions](../jsonpolymorphismoptions/)\>) |  |
| void [init_PropertyMetadataInitializer](./init_propertymetadatainitializer/)([Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerContext](../../system.text.json.serialization/jsonserializercontext/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonPropertyInfoBase](../jsonpropertyinfobase/)\>\>\>\>) |  |
| void [init_PropertyMetadataInitializerFast](./init_propertymetadatainitializerfast/)([PropertyMetadataInitializerFn](./propertymetadatainitializerfn/)) |  |
| void [init_SerializeHandler](./init_serializehandler/)([Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T\>) |  |
| void [init_SerializeHandlerFast](./init_serializehandlerfast/)([SerializeHandlerFn](./serializehandlerfn/), void \*) |  |
| void [init_TypeClassifierFactory](./init_typeclassifierfactory/)([System::SharedPtr](../../system/sharedptr/)\<[JsonTypeClassifierFactoryBase](../../system.text.json.serialization/jsontypeclassifierfactorybase/)\>) |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
|  [JsonObjectInfoValues](./jsonobjectinfovalues/)([Func](../../system/func/)\<T\>, [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>\>\>, T\>, [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerContext](../../system.text.json.serialization/jsonserializercontext/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonPropertyInfoBase](../jsonpropertyinfobase/)\>\>\>\>, [Func](../../system/func/)\<[System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<[System::SharedPtr](../../system/sharedptr/)\<[JsonParameterInfoValues](../jsonparameterinfovalues/)\>\>\>\>, [JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/), [System::SharedPtr](../../system/sharedptr/)\<[JsonPolymorphismOptions](../jsonpolymorphismoptions/)\>, [Action](../../system/action/)\<[System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonTypeClassifierFactoryBase](../../system.text.json.serialization/jsontypeclassifierfactorybase/)\>) |  |
|  [JsonObjectInfoValues](./jsonobjectinfovalues/)() |  |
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
| [ObjectCreatorFn](./objectcreatorfn/) |  |
| [PropertyMetadataInitializerFn](./propertymetadatainitializerfn/) |  |
| [SerializeHandlerFn](./serializehandlerfn/) |  |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Slides](../../)