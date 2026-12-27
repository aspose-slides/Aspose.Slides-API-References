---
title: JsonHelpers
second_title: Aspose.Slides for C++ API Reference
description: JsonHelpers class
type: docs
weight: 144
url: /system.text.json/jsonhelpers/
---
## JsonHelpers class




```cpp
class JsonHelpers
```

## Methods

| Method | Description |
| --- | --- |
| static **bool** [AreEqualJsonNumbers](./areequaljsonnumbers/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::Dictionary](../../system.collections.generic/dictionary/)\<TKey, TValue\>\> [CreateDictionaryFromCollection](./createdictionaryfromcollection/)([System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IEnumerable](../../system.collections.generic/ienumerable/)\<[Collections::Generic::KeyValuePair](../../system.collections.generic/keyvaluepair/)\<TKey, TValue\>\>\>, [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IEqualityComparer](../../system.collections.generic/iequalitycomparer/)\<TKey\>\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\> [EscapeValue](./escapevalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[RegularExpressions::Regex](../../system.text.regularexpressions/regex/)\> [get_IntegerRegex](./get_integerregex/)() |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\> [GetEscapedPropertyNameSection](./getescapedpropertynamesection/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>) |  |
| static [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\> [GetUnescapedSpan](./getunescapedspan/)([Utf8JsonReader](../utf8jsonreader/)&) |  |
| static **bool** [IsDigit](./isdigit/)(**uint8_t**) |  |
| static **bool** [IsInRangeInclusive](./isinrangeinclusive/)(**uint32_t**, **uint32_t**, **uint32_t**) |  |
| static **bool** [IsInRangeInclusive](./isinrangeinclusive/)(**int32_t**, **int32_t**, **int32_t**) |  |
| static **bool** [IsInRangeInclusive](./isinrangeinclusive/)(**int64_t**, **int64_t**, **int64_t**) |  |
| static **bool** [IsInRangeInclusive](./isinrangeinclusive/)([JsonTokenType](../jsontokentype/), [JsonTokenType](../jsontokentype/), [JsonTokenType](../jsontokentype/)) |  |
| static **bool** [IsValidDateTimeOffsetParseLength](./isvaliddatetimeoffsetparselength/)(**int32_t**) |  |
| static **bool** [IsValidUnescapedDateTimeOffsetParseLength](./isvalidunescapeddatetimeoffsetparselength/)(**int32_t**) |  |
|  [JsonHelpers](./jsonhelpers/)() |  |
| static void [ReadWithVerify](./readwithverify/)([Utf8JsonReader](../utf8jsonreader/)&) |  |
| static **bool** [RequiresSpecialNumberHandlingOnWrite](./requiresspecialnumberhandlingonwrite/)([Nullable](../../system/nullable/)\<[Serialization::JsonNumberHandling](../../system.text.json.serialization/jsonnumberhandling/)\>) |  |
| static void [SkipWithVerify](./skipwithverify/)([Utf8JsonReader](../utf8jsonreader/)&) |  |
| static void [StableSortByKey](./stablesortbykey/)([System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::List](../../system.collections.generic/list/)\<T\>\>, [Func](../../system/func/)\<T, TKey\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<T\>\> [TraverseGraphWithTopologicalSort](./traversegraphwithtopologicalsort/)(T, [Func](../../system/func/)\<T, [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::ICollection](../../system.collections.generic/icollection/)\<T\>\>\>, [System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::IEqualityComparer](../../system.collections.generic/iequalitycomparer/)\<T\>\>) |  |
| static **bool** [TryAdvanceWithOptionalReadAhead](./tryadvancewithoptionalreadahead/)([Utf8JsonReader](../utf8jsonreader/)&, **bool**) |  |
| static **bool** [TryLookupUtf8Key](./trylookuputf8key/)([System::SharedPtr](../../system/sharedptr/)\<[Collections::Generic::Dictionary](../../system.collections.generic/dictionary/)\<[String](../../system/string/), TValue\>\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, TValue&) |  |
| static **bool** [TryParseAsISO](./tryparseasiso/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [DateTime](../../system/datetime/)&) |  |
| static **bool** [TryParseAsISO](./tryparseasiso/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [DateTimeOffset](../../system/datetimeoffset/)&) |  |
| static **bool** [TrySkipPartial](./tryskippartial/)([Utf8JsonReader](../utf8jsonreader/)&) |  |
| static void [ValidateInt32MaxArrayLength](./validateint32maxarraylength/)(**uint32_t**) |  |
## See Also

* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)