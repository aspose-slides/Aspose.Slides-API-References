---
title: Utf8JsonWriter
second_title: Aspose.Slides for C++ API Reference
description: Utf8JsonWriter class
type: docs
weight: 378
url: /system.text.json/utf8jsonwriter/
---
## Utf8JsonWriter class




```cpp
class Utf8JsonWriter : public System::IDisposable
```

## Methods

| Method | Description |
| --- | --- |
| void [Dispose](./dispose/)() override | Does nothing. |
| virtual **bool** [Equals](../../system/object/equals/)([ptr](../../system/object/ptr/)) | Compares objects using C# [Object.Equals](../../system/object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&[IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../../system/issmartptr/)\<T1\>::value&&\![IsSmartPtr](../../system/issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../../system/object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../../system/object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../../system/object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../../system/object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| void [Flush](./flush/)() |  |
| **int64_t** [get_BytesCommitted](./get_bytescommitted/)() |  |
| **int32_t** [get_BytesPending](./get_bytespending/)() |  |
| **int32_t** [get_CurrentDepth](./get_currentdepth/)() |  |
| [JsonWriterOptions](../jsonwriteroptions/) [get_Options](./get_options/)() |  |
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
| void [Reset](./reset/)() |  |
| void [Reset](./reset/)([System::SharedPtr](../../system/sharedptr/)\<[IO::Stream](../../system.io/stream/)\>) |  |
| void [Reset](./reset/)([System::SharedPtr](../../system/sharedptr/)\<[IO::Stream](../../system.io/stream/)\>, [JsonWriterOptions](../jsonwriteroptions/)) |  |
| void [Reset](./reset/)([System::SharedPtr](../../system/sharedptr/)\<[Buffers::IBufferWriter](../../system.buffers/ibufferwriter/)\<**uint8_t**\>\>) |  |
| void [Reset](./reset/)([System::SharedPtr](../../system/sharedptr/)\<[Buffers::IBufferWriter](../../system.buffers/ibufferwriter/)\<**uint8_t**\>\>, [JsonWriterOptions](../jsonwriteroptions/)) |  |
| virtual void [SetTemplateWeakPtr](../../system/object/settemplateweakptr/)(**uint32_t**) | Set n'th template argument a weak pointer (rather than shared). Allows switching pointers in containers to weak mode. |
| int [SharedCount](../../system/object/sharedcount/)() const | Gets current value of shared reference counter. |
| [Object](../../system/object/) \* [SharedRefAdded](../../system/object/sharedrefadded/)() | Increments shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| int [SharedRefRemovedSafe](../../system/object/sharedrefremovedsafe/)() | Decrements and returns shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual [String](../../system/string/) [ToString](../../system/object/tostring/)() const | Analog of C# [Object.ToString()](../../system/object/tostring/) method. Enables converting custom objects to string. |
| static const [TypeInfo](../../system/typeinfo/)& [Type](../../system/object/type/)() | Implements C# typeof([System.Object](../../system/object/)) construct. |
| void [Unlock](../../system/object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../../system/lockcontext/) sentry object. |
|  [Utf8JsonWriter](./utf8jsonwriter/)([System::SharedPtr](../../system/sharedptr/)\<[Buffers::IBufferWriter](../../system.buffers/ibufferwriter/)\<**uint8_t**\>\>, [JsonWriterOptions](../jsonwriteroptions/)) |  |
|  [Utf8JsonWriter](./utf8jsonwriter/)([System::SharedPtr](../../system/sharedptr/)\<[IO::Stream](../../system.io/stream/)\>, [JsonWriterOptions](../jsonwriteroptions/)) |  |
| Detail::SmartPtrCounter \* [WeakRefAdded](../../system/object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WeakRefRemoved](../../system/object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| void [WriteBase64String](./writebase64string/)([JsonEncodedText](../jsonencodedtext/), [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteBase64String](./writebase64string/)([String](../../system/string/), [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteBase64String](./writebase64string/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteBase64String](./writebase64string/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteBase64StringSegment](./writebase64stringsegment/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **bool**) |  |
| void [WriteBase64StringValue](./writebase64stringvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteBoolean](./writeboolean/)([JsonEncodedText](../jsonencodedtext/), **bool**) |  |
| void [WriteBoolean](./writeboolean/)([String](../../system/string/), **bool**) |  |
| void [WriteBoolean](./writeboolean/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **bool**) |  |
| void [WriteBoolean](./writeboolean/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **bool**) |  |
| void [WriteBooleanValue](./writebooleanvalue/)(**bool**) |  |
| void [WriteEndArray](./writeendarray/)() |  |
| void [WriteEndObject](./writeendobject/)() |  |
| void [WriteNull](./writenull/)([JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteNull](./writenull/)([String](../../system/string/)) |  |
| void [WriteNull](./writenull/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteNull](./writenull/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteNullValue](./writenullvalue/)() |  |
| void [WriteNumber](./writenumber/)([JsonEncodedText](../jsonencodedtext/), [Decimal](../../system/decimal/)) |  |
| void [WriteNumber](./writenumber/)([String](../../system/string/), [Decimal](../../system/decimal/)) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Decimal](../../system/decimal/)) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Decimal](../../system/decimal/)) |  |
| void [WriteNumber](./writenumber/)([JsonEncodedText](../jsonencodedtext/), **double**) |  |
| void [WriteNumber](./writenumber/)([String](../../system/string/), **double**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **double**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **double**) |  |
| void [WriteNumber](./writenumber/)([JsonEncodedText](../jsonencodedtext/), **float**) |  |
| void [WriteNumber](./writenumber/)([String](../../system/string/), **float**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **float**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **float**) |  |
| void [WriteNumber](./writenumber/)([JsonEncodedText](../jsonencodedtext/), **int64_t**) |  |
| void [WriteNumber](./writenumber/)([String](../../system/string/), **int64_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **int64_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **int64_t**) |  |
| void [WriteNumber](./writenumber/)([JsonEncodedText](../jsonencodedtext/), **int32_t**) |  |
| void [WriteNumber](./writenumber/)([String](../../system/string/), **int32_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **int32_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **int32_t**) |  |
| void [WriteNumber](./writenumber/)([JsonEncodedText](../jsonencodedtext/), **uint64_t**) |  |
| void [WriteNumber](./writenumber/)([String](../../system/string/), **uint64_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **uint64_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **uint64_t**) |  |
| void [WriteNumber](./writenumber/)([JsonEncodedText](../jsonencodedtext/), **uint32_t**) |  |
| void [WriteNumber](./writenumber/)([String](../../system/string/), **uint32_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **uint32_t**) |  |
| void [WriteNumber](./writenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **uint32_t**) |  |
| void [WriteNumberValue](./writenumbervalue/)([Decimal](../../system/decimal/)) |  |
| void [WriteNumberValue](./writenumbervalue/)(**double**) |  |
| void [WriteNumberValue](./writenumbervalue/)(**float**) |  |
| void [WriteNumberValue](./writenumbervalue/)(**int32_t**) |  |
| void [WriteNumberValue](./writenumbervalue/)(**int64_t**) |  |
| void [WriteNumberValue](./writenumbervalue/)(**uint32_t**) |  |
| void [WriteNumberValue](./writenumbervalue/)(**uint64_t**) |  |
| void [WritePropertyName](./writepropertyname/)([JsonEncodedText](../jsonencodedtext/)) |  |
| void [WritePropertyName](./writepropertyname/)([String](../../system/string/)) |  |
| void [WritePropertyName](./writepropertyname/)(const char16_t \*) |  |
| void [WritePropertyName](./writepropertyname/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WritePropertyName](./writepropertyname/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteRawValue](./writerawvalue/)([String](../../system/string/), **bool**) |  |
| void [WriteRawValue](./writerawvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **bool**) |  |
| void [WriteRawValue](./writerawvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **bool**) |  |
| void [WriteRawValue](./writerawvalue/)([Buffers::ReadOnlySequence](../../system.buffers/readonlysequence/)\<**uint8_t**\>, **bool**) |  |
| void [WriteStartArray](./writestartarray/)() |  |
| void [WriteStartArray](./writestartarray/)([JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteStartArray](./writestartarray/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteStartArray](./writestartarray/)([String](../../system/string/)) |  |
| void [WriteStartArray](./writestartarray/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteStartObject](./writestartobject/)() |  |
| void [WriteStartObject](./writestartobject/)([JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteStartObject](./writestartobject/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteStartObject](./writestartobject/)([String](../../system/string/)) |  |
| void [WriteStartObject](./writestartobject/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteString](./writestring/)([JsonEncodedText](../jsonencodedtext/), [DateTime](../../system/datetime/)) |  |
| void [WriteString](./writestring/)([String](../../system/string/), [DateTime](../../system/datetime/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [DateTime](../../system/datetime/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [DateTime](../../system/datetime/)) |  |
| void [WriteString](./writestring/)([JsonEncodedText](../jsonencodedtext/), [DateTimeOffset](../../system/datetimeoffset/)) |  |
| void [WriteString](./writestring/)([String](../../system/string/), [DateTimeOffset](../../system/datetimeoffset/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [DateTimeOffset](../../system/datetimeoffset/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [DateTimeOffset](../../system/datetimeoffset/)) |  |
| void [WriteString](./writestring/)([JsonEncodedText](../jsonencodedtext/), [Guid](../../system/guid/)) |  |
| void [WriteString](./writestring/)([String](../../system/string/), [Guid](../../system/guid/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Guid](../../system/guid/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Guid](../../system/guid/)) |  |
| void [WriteString](./writestring/)([JsonEncodedText](../jsonencodedtext/), [JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteString](./writestring/)([String](../../system/string/), [JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteString](./writestring/)([String](../../system/string/), [String](../../system/string/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteString](./writestring/)([JsonEncodedText](../jsonencodedtext/), [String](../../system/string/)) |  |
| void [WriteString](./writestring/)([JsonEncodedText](../jsonencodedtext/), [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteString](./writestring/)([String](../../system/string/), [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteString](./writestring/)([JsonEncodedText](../jsonencodedtext/), [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteString](./writestring/)([String](../../system/string/), [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [String](../../system/string/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [String](../../system/string/)) |  |
| void [WriteStringValue](./writestringvalue/)([DateTime](../../system/datetime/)) |  |
| void [WriteStringValue](./writestringvalue/)([DateTimeOffset](../../system/datetimeoffset/)) |  |
| void [WriteStringValue](./writestringvalue/)([Guid](../../system/guid/)) |  |
| void [WriteStringValue](./writestringvalue/)([JsonEncodedText](../jsonencodedtext/)) |  |
| void [WriteStringValue](./writestringvalue/)([String](../../system/string/)) |  |
| void [WriteStringValue](./writestringvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| void [WriteStringValue](./writestringvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| void [WriteStringValueSegment](./writestringvaluesegment/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, **bool**) |  |
| void [WriteStringValueSegment](./writestringvaluesegment/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **bool**) |  |
| virtual  [~Object](../../system/object/~object/)() | Destroys object. Frees all internal data structures. |
## See Also

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)