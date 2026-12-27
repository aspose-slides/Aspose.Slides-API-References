---
title: JsonReaderHelper
second_title: Aspose.Slides for C++ API Reference
description: JsonReaderHelper class
type: docs
weight: 209
url: /system.text.json/jsonreaderhelper/
---
## JsonReaderHelper class




```cpp
class JsonReaderHelper
```

## Methods

| Method | Description |
| --- | --- |
| static void [AppendEscapedPropertyName](./appendescapedpropertyname/)([ValueStringBuilder](../../system.text/valuestringbuilder/)&, [String](../../system/string/)) |  |
| static void [AppendEscapedPropertyName](./appendescapedpropertyname/)([System::SharedPtr](../../system/sharedptr/)\<[StringBuilder](../../system.text/stringbuilder/)\>, [String](../../system/string/)) |  |
| static **bool** [ContainsSpecialCharacters](./containsspecialcharacters/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static [ValueTuple](../../system/valuetuple/)\<**int32_t**, **int32_t**\> [CountNewLines](./countnewlines/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static [String](../../system/string/) [GetTextFromUtf8](./gettextfromutf8/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\> [GetUnescaped](./getunescaped/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static [String](../../system/string/) [GetUnescapedString](./getunescapedstring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static **int32_t** [GetUtf8ByteCount](./getutf8bytecount/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static **int32_t** [GetUtf8FromText](./getutf8fromtext/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Span](../../system/span/)\<**uint8_t**\>) |  |
| static **int32_t** [IndexOfFirstNonWhiteSpace](./indexoffirstnonwhitespace/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static **int32_t** [IndexOfQuoteOrAnyControlOrBackSlash](./indexofquoteoranycontrolorbackslash/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static **bool** [IsHexDigit](./ishexdigit/)(**uint8_t**) |  |
| static **bool** [IsTokenTypePrimitive](./istokentypeprimitive/)([JsonTokenType](../jsontokentype/)) |  |
|  [JsonReaderHelper](./jsonreaderhelper/)() |  |
| static [JsonValueKind](../jsonvaluekind/) [ToValueKind](./tovaluekind/)([JsonTokenType](../jsontokentype/)) |  |
| static [String](../../system/string/) [TranscodeHelper](./transcodehelper/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static **int32_t** [TranscodeHelper](./transcodehelper/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<char16_t\>) |  |
| static **bool** [TryDecodeBase64](./trydecodebase64/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\>&) |  |
| static **bool** [TryDecodeBase64InPlace](./trydecodebase64inplace/)([Span](../../system/span/)\<**uint8_t**\>, [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\>&) |  |
| static **bool** [TryGetEscapedDateTime](./trygetescapeddatetime/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [DateTime](../../system/datetime/)&) |  |
| static **bool** [TryGetEscapedDateTimeOffset](./trygetescapeddatetimeoffset/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [DateTimeOffset](../../system/datetimeoffset/)&) |  |
| static **bool** [TryGetEscapedGuid](./trygetescapedguid/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Guid](../../system/guid/)&) |  |
| static **bool** [TryGetFloatingPointConstant](./trygetfloatingpointconstant/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **float**&) |  |
| static **bool** [TryGetFloatingPointConstant](./trygetfloatingpointconstant/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **double**&) |  |
| static **bool** [TryGetUnescapedBase64Bytes](./trygetunescapedbase64bytes/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [System::SharedPtr](../../system/sharedptr/)\<[Array](../../system/array/)\<**uint8_t**\>\>&) |  |
| static **bool** [TryGetValue](./trygetvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **bool**, [DateTime](../../system/datetime/)&) |  |
| static **bool** [TryGetValue](./trygetvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **bool**, [DateTimeOffset](../../system/datetimeoffset/)&) |  |
| static **bool** [TryGetValue](./trygetvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, **bool**, [Guid](../../system/guid/)&) |  |
| static **bool** [TryUnescape](./tryunescape/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static void [Unescape](./unescape/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static void [Unescape](./unescape/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**, **int32_t**&) |  |
| static **bool** [UnescapeAndCompare](./unescapeandcompare/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static **bool** [UnescapeAndCompare](./unescapeandcompare/)([Buffers::ReadOnlySequence](../../system.buffers/readonlysequence/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static **bool** [UnescapeAndCompareBothInputs](./unescapeandcomparebothinputs/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ValidateUtf8](./validateutf8/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
## See Also

* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)