---
title: JsonObjectConverter
second_title: Aspose.Slides for C++ API Reference
description: JsonObjectConverter class
type: docs
weight: 417
url: /system.text.json.serialization.converters/jsonobjectconverter/
---
## JsonObjectConverter class




```cpp
class JsonObjectConverter : public System::Text::Json::Serialization::JsonConverter<System::SharedPtr<Nodes::JsonObject>>
```

## Methods

| Method | Description |
| --- | --- |
| **bool** [CanConvert](../../system.text.json.serialization/jsonconverter/canconvert/)(const [System::TypeInfo](../../system/typeinfo/)&) override |  |
| void [ConfigureJsonTypeInfo](./configurejsontypeinfo/)([System::SharedPtr](../../system/sharedptr/)\<[Metadata::JsonTypeInfoBase](../../system.text.json.serialization.metadata/jsontypeinfobase/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| virtual **bool** [get_HandleNull](../../system.text.json.serialization/jsonconverter/get_handlenull/)() |  |
| [System::TypeInfo](../../system/typeinfo/) [get_Type](../../system.text.json.serialization/jsonconverter/get_type/)() override |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [System::SharedPtr](../../system/sharedptr/)\<[Nodes::JsonObject](../../system.text.json.nodes/jsonobject/)\> [Read](./read/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, const [System::TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[Nodes::JsonObject](../../system.text.json.nodes/jsonobject/)\> [ReadAsJsonElement](./readasjsonelement/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, [Nodes::JsonNodeOptions](../../system.text.json.nodes/jsonnodeoptions/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[Nodes::JsonObject](../../system.text.json.nodes/jsonobject/)\> [ReadAsJsonNode](./readasjsonnode/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, [Nodes::JsonNodeOptions](../../system.text.json.nodes/jsonnodeoptions/)) |  |
| virtual T [ReadAsPropertyName](../../system.text.json.serialization/jsonconverter/readaspropertyname/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, const [System::TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) |  |
| void [ReadElementAndSetProperty](./readelementandsetproperty/)([System::SharedPtr](../../system/sharedptr/)\<[Object](../../system/object/)\>, [String](../../system/string/), [Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>, [ReadStack](../../system.text.json/readstack/)&) override |  |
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
| void [Write](./write/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Nodes::JsonObject](../../system.text.json.nodes/jsonobject/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| virtual void [WriteAsPropertyName](../../system.text.json.serialization/jsonconverter/writeaspropertyname/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) |  |
| void [WriteExtensionDataValue](./writeextensiondatavalue/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, [System::SharedPtr](../../system/sharedptr/)\<[Nodes::JsonObject](../../system.text.json.nodes/jsonobject/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## See Also

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Slides](../../)