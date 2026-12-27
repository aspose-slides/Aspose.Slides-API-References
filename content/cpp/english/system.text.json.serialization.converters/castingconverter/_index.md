---
title: CastingConverter
second_title: Aspose.Slides for C++ API Reference
description: CastingConverter class
type: docs
weight: 53
url: /system.text.json.serialization.converters/castingconverter/
---
## CastingConverter class




```cpp
template<typename T>class CastingConverter : public System::Text::Json::Serialization::JsonConverter<T>
```

## Methods

| Method | Description |
| --- | --- |
| **bool** [CanConvert](../../system.text.json.serialization/jsonconverter/canconvert/)(const [System::TypeInfo](../../system/typeinfo/)&) override |  |
|  [CastingConverter](./castingconverter/)([System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\>) |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| [System::TypeInfo](../../system/typeinfo/) [get_ElementType](./get_elementtype/)() override |  |
| **bool** [get_HandleNull](./get_handlenull/)() override |  |
| [System::TypeInfo](../../system/typeinfo/) [get_KeyType](./get_keytype/)() override |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\> [get_NullableElementConverter](./get_nullableelementconverter/)() override |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonConverterBase](../../system.text.json.serialization/jsonconverterbase/)\> [get_SourceConverterForCastingConverter](./get_sourceconverterforcastingconverter/)() override |  |
| **bool** [get_SupportsCreateObjectDelegate](./get_supportscreateobjectdelegate/)() override |  |
| [System::TypeInfo](../../system/typeinfo/) [get_Type](../../system.text.json.serialization/jsonconverter/get_type/)() override |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| [JsonValueType](../../system.text.json.serialization/jsonvaluetype/) [GetSupportedJsonValueTypes](./getsupportedjsonvaluetypes/)([JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)) override |  |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| **bool** [OnTryRead](./ontryread/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, const [System::TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>, [ReadStack](../../system.text.json/readstack/)&, T&) override |  |
| **bool** [OnTryWrite](./ontrywrite/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>, [WriteStack](../../system.text.json/writestack/)&) override |  |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| T [Read](./read/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, const [System::TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| T [ReadAsPropertyName](./readaspropertyname/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, const [System::TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| T [ReadAsPropertyNameCore](./readaspropertynamecore/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, const [System::TypeInfo](../../system/typeinfo/)&, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| T [ReadNumberWithCustomHandling](./readnumberwithcustomhandling/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, [JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/), [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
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
| void [Write](./write/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| void [WriteAsPropertyName](./writeaspropertyname/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| void [WriteAsPropertyNameCore](./writeaspropertynamecore/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>, **bool**) override |  |
| void [WriteNumberWithCustomHandling](./writenumberwithcustomhandling/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, T, [JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)) override |  |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## See Also

* Class [JsonConverter](../../system.text.json.serialization/jsonconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Slides](../../)