---
title: JsonElement
second_title: Aspose.Slides for C++ API Reference
description: JsonElement class
type: docs
weight: 118
url: /system.text.json/jsonelement/
---
## JsonElement class




```cpp
class JsonElement : public System::Object,
                    public System::Details::BoxableObjectBase
```

## Methods

| Method | Description |
| --- | --- |
| [JsonElement](./) [Clone](./clone/)() |  |
| static **bool** [DeepEquals](./deepequals/)([JsonElement](./), [JsonElement](./)) |  |
| **JsonElement::ArrayEnumerator** [EnumerateArray](./enumeratearray/)() |  |
| **JsonElement::ObjectEnumerator** [EnumerateObject](./enumerateobject/)() |  |
| **bool** [Equals](./equals/)(const [JsonElement](./)&) const |  |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| [JsonValueKind](../jsonvaluekind/) [get_ValueKind](./get_valuekind/)() |  |
| **int32_t** [GetArrayLength](./getarraylength/)() |  |
| **bool** [GetBoolean](./getboolean/)() |  |
| **uint8_t** [GetByte](./getbyte/)() |  |
| [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\> [GetBytesFromBase64](./getbytesfrombase64/)() |  |
| Detail::SmartPtrCounter \* [GetCounter](../../system/object/getcounter/)() | Gets reference counter data structure associated with the object. |
| [DateTime](../../system/datetime/) [GetDateTime](./getdatetime/)() |  |
| [DateTimeOffset](../../system/datetimeoffset/) [GetDateTimeOffset](./getdatetimeoffset/)() |  |
| [Decimal](../../system/decimal/) [GetDecimal](./getdecimal/)() |  |
| **double** [GetDouble](./getdouble/)() |  |
| [Guid](../../system/guid/) [GetGuid](./getguid/)() |  |
| virtual **int32_t** [GetHashCode](../../system/object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../../system/object/gethashcode/) method. Enables hashing of custom objects. |
| **int16_t** [GetInt16](./getint16/)() |  |
| **int32_t** [GetInt32](./getint32/)() |  |
| **int64_t** [GetInt64](./getint64/)() |  |
| [JsonElement](./) [GetProperty](./getproperty/)([String](../../system/string/)) |  |
| [JsonElement](./) [GetProperty](./getproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| [JsonElement](./) [GetProperty](./getproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| **int32_t** [GetPropertyCount](./getpropertycount/)() |  |
| [String](../../system/string/) [GetRawText](./getrawtext/)() |  |
| **int8_t** [GetSByte](./getsbyte/)() |  |
| **float** [GetSingle](./getsingle/)() |  |
| [String](../../system/string/) [GetString](./getstring/)() |  |
| virtual const [TypeInfo](../../system/typeinfo/)& [GetType](../../system/object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../../system/object/gettype/) call. |
| **uint16_t** [GetUInt16](./getuint16/)() |  |
| **uint32_t** [GetUInt32](./getuint32/)() |  |
| **uint64_t** [GetUInt64](./getuint64/)() |  |
| [JsonElement](./) [idx_get](./idx_get/)(**int32_t**) |  |
| virtual **bool** [Is](../../system/object/is/)(const [TypeInfo](../../system/typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
|  [JsonElement](./jsonelement/)() |  |
| void [Lock](../../system/object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| virtual [ptr](../../system/object/ptr/) [MemberwiseClone](../../system/object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../../system/object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../../system/object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../../system/object/object/)([Object](../../system/object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| **bool** [operator!=](./operator_not_equal/)(const [JsonElement](./)&) const |  |
| [Object](../../system/object/)& [operator=](../../system/object/operator_equal/)([Object](../../system/object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| **bool** [operator==](./operator_equal_equal/)(const [JsonElement](./)&) const |  |
| static [JsonElement](./) [Parse](./parse/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [JsonDocumentOptions](../jsondocumentoptions/)) |  |
| static [JsonElement](./) [Parse](./parse/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [JsonDocumentOptions](../jsondocumentoptions/)) |  |
| static [JsonElement](./) [Parse](./parse/)([String](../../system/string/), [JsonDocumentOptions](../jsondocumentoptions/)) |  |
| static [JsonElement](./) [ParseValue](./parsevalue/)([Utf8JsonReader](../utf8jsonreader/)&) |  |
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
| [String](../../system/string/) [ToString](./tostring/)() const override | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| **bool** [TryGetByte](./trygetbyte/)(**uint8_t**&) |  |
| **bool** [TryGetBytesFromBase64](./trygetbytesfrombase64/)([System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\>&) |  |
| **bool** [TryGetDateTime](./trygetdatetime/)([DateTime](../../system/datetime/)&) |  |
| **bool** [TryGetDateTimeOffset](./trygetdatetimeoffset/)([DateTimeOffset](../../system/datetimeoffset/)&) |  |
| **bool** [TryGetDecimal](./trygetdecimal/)([Decimal](../../system/decimal/)&) |  |
| **bool** [TryGetDouble](./trygetdouble/)(**double**&) |  |
| **bool** [TryGetGuid](./trygetguid/)([Guid](../../system/guid/)&) |  |
| **bool** [TryGetInt16](./trygetint16/)(**int16_t**&) |  |
| **bool** [TryGetInt32](./trygetint32/)(**int32_t**&) |  |
| **bool** [TryGetInt64](./trygetint64/)(**int64_t**&) |  |
| **bool** [TryGetProperty](./trygetproperty/)([String](../../system/string/), [JsonElement](./)&) |  |
| **bool** [TryGetProperty](./trygetproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [JsonElement](./)&) |  |
| **bool** [TryGetProperty](./trygetproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [JsonElement](./)&) |  |
| **bool** [TryGetSByte](./trygetsbyte/)(**int8_t**&) |  |
| **bool** [TryGetSingle](./trygetsingle/)(**float**&) |  |
| **bool** [TryGetUInt16](./trygetuint16/)(**uint16_t**&) |  |
| **bool** [TryGetUInt32](./trygetuint32/)(**uint32_t**&) |  |
| **bool** [TryGetUInt64](./trygetuint64/)(**uint64_t**&) |  |
| static **bool** [TryParseValue](./tryparsevalue/)([Utf8JsonReader](../utf8jsonreader/)&, [Nullable](../../system/nullable/)\<[JsonElement](./)\>&) |  |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
| **bool** [ValueEquals](./valueequals/)([String](../../system/string/)) |  |
| **bool** [ValueEquals](./valueequals/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| **bool** [ValueEquals](./valueequals/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WriteTo](./writeto/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../utf8jsonwriter/)\>) |  |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## See Also

* Class [Object](../../system/object/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)