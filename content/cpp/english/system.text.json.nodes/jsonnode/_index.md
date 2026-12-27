---
title: JsonNode
second_title: Aspose.Slides for C++ API Reference
description: JsonNode class
type: docs
weight: 14
url: /system.text.json.nodes/jsonnode/
---
## JsonNode class




```cpp
class JsonNode : public virtual System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonArray](../jsonarray/)\> [AsArray](./asarray/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonObject](../jsonobject/)\> [AsObject](./asobject/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonValueBase](../jsonvaluebase/)\> [AsValue](./asvalue/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [DeepClone](./deepclone/)() |  |
| static **bool** [DeepEquals](./deepequals/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\> [get_Options](./get_options/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [get_Parent](./get_parent/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [get_Root](./get_root/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| **int32_t** [GetElementIndex](./getelementindex/)() |  |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| [String](../../system/string/) [GetPath](./getpath/)() |  |
| [String](../../system/string/) [GetPropertyName](./getpropertyname/)() |  |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| T [GetValue](./getvalue/)() |  |
| [JsonValueKind](../../system.text.json/jsonvaluekind/) [GetValueKind](./getvaluekind/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [idx_get](./idx_get/)(**int32_t**) |  |
| [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [idx_get](./idx_get/)([String](../../system/string/)) |  |
| void [idx_set](./idx_set/)(**int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| void [idx_set](./idx_set/)([String](../../system/string/), [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [Parse](./parse/)([Utf8JsonReader](../../system.text.json/utf8jsonreader/)&, [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [Parse](./parse/)([String](../../system/string/), [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>, [JsonDocumentOptions](../../system.text.json/jsondocumentoptions/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [Parse](./parse/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>, [JsonDocumentOptions](../../system.text.json/jsondocumentoptions/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [Parse](./parse/)([System::SharedPtr](../../system/sharedptr/)\<[IO::Stream](../../system.io/stream/)\>, [Nullable](../../system/nullable/)\<[JsonNodeOptions](../jsonnodeoptions/)\>, [JsonDocumentOptions](../../system.text.json/jsondocumentoptions/)) |  |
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
| static **bool** [to_Boolean](./to_boolean/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**bool**\> [to_BooleanNullable](./to_booleannullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **uint8_t** [to_Byte](./to_byte/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint8_t**\> [to_ByteNullable](./to_bytenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static char16_t [to_Char](./to_char/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<char16_t\> [to_CharNullable](./to_charnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [DateTime](../../system/datetime/) [to_DateTime](./to_datetime/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<[DateTime](../../system/datetime/)\> [to_DateTimeNullable](./to_datetimenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [DateTimeOffset](../../system/datetimeoffset/) [to_DateTimeOffset](./to_datetimeoffset/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<[DateTimeOffset](../../system/datetimeoffset/)\> [to_DateTimeOffsetNullable](./to_datetimeoffsetnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Decimal](../../system/decimal/) [to_Decimal](./to_decimal/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<[Decimal](../../system/decimal/)\> [to_DecimalNullable](./to_decimalnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **double** [to_Double](./to_double/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**double**\> [to_DoubleNullable](./to_doublenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Guid](../../system/guid/) [to_Guid](./to_guid/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<[Guid](../../system/guid/)\> [to_GuidNullable](./to_guidnullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **int16_t** [to_Int16](./to_int16/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**int16_t**\> [to_Int16Nullable](./to_int16nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **int32_t** [to_Int32](./to_int32/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**int32_t**\> [to_Int32Nullable](./to_int32nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **int64_t** [to_Int64](./to_int64/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**int64_t**\> [to_Int64Nullable](./to_int64nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**bool**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**bool**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**uint8_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**uint8_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(char16_t) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<char16_t\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([DateTime](../../system/datetime/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<[DateTime](../../system/datetime/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([DateTimeOffset](../../system/datetimeoffset/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<[DateTimeOffset](../../system/datetimeoffset/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Decimal](../../system/decimal/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<[Decimal](../../system/decimal/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**double**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**double**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Guid](../../system/guid/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<[Guid](../../system/guid/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**int16_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**int16_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**int32_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**int32_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**int64_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**int64_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**int8_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**int8_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**float**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**float**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([String](../../system/string/)) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**uint16_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**uint16_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**uint32_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**uint32_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)(**uint64_t**) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\> [to_JsonNode](./to_jsonnode/)([Nullable](../../system/nullable/)\<**uint64_t**\>) |  |
| static **int8_t** [to_SByte](./to_sbyte/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**int8_t**\> [to_SByteNullable](./to_sbytenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **float** [to_Single](./to_single/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**float**\> [to_SingleNullable](./to_singlenullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [String](../../system/string/) [to_String](./to_string/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **uint16_t** [to_UInt16](./to_uint16/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint16_t**\> [to_UInt16Nullable](./to_uint16nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **uint32_t** [to_UInt32](./to_uint32/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint32_t**\> [to_UInt32Nullable](./to_uint32nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static **uint64_t** [to_UInt64](./to_uint64/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| static [Nullable](../../system/nullable/)\<**uint64_t**\> [to_UInt64Nullable](./to_uint64nullable/)([System::SharedPtr](../../system/sharedptr/)\<[JsonNode](./)\>) |  |
| [String](../../system/string/) [ToJsonString](./tojsonstring/)([System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) |  |
| [String](../../system/string/) [ToString](./tostring/)() const override | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual void [WriteTo](./writeto/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) |  |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Text::Json::Nodes](../)
* Library [Aspose.Slides](../../)