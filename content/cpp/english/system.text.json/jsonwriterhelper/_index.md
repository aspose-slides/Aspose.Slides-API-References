---
title: JsonWriterHelper
second_title: Aspose.Slides for C++ API Reference
description: JsonWriterHelper class
type: docs
weight: 287
url: /system.text.json/jsonwriterhelper/
---
## JsonWriterHelper class




```cpp
class JsonWriterHelper
```

## Methods

| Method | Description |
| --- | --- |
| static void [EscapeString](./escapestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>, **int32_t**&) |  |
| static void [EscapeString](./escapestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>, **int32_t**&, **int32_t**&, **bool**) |  |
| static void [EscapeString](./escapestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Span](../../system/span/)\<char16_t\>, **int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>, **int32_t**&) |  |
| static void [EscapeString](./escapestring/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Span](../../system/span/)\<char16_t\>, **int32_t**, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>, **int32_t**&, **int32_t**&, **bool**) |  |
| static **int32_t** [GetMaxEscapedLength](./getmaxescapedlength/)(**int32_t**, **int32_t**) |  |
|  [JsonWriterHelper](./jsonwriterhelper/)() |  |
| static **int32_t** [NeedsEscaping](./needsescaping/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>) |  |
| static **int32_t** [NeedsEscaping](./needsescaping/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [System::SharedPtr](../../system/sharedptr/)\<[Encodings::Web::JavaScriptEncoder](../../system.text.encodings.web/javascriptencoder/)\>) |  |
| static [Buffers::OperationStatus](../../system.buffers/operationstatus/) [ToUtf8](./toutf8/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static void [TrimDateTimeOffset](./trimdatetimeoffset/)([Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) |  |
| static void [ValidateDouble](./validatedouble/)(**double**) |  |
| static void [ValidateIndentCharacter](./validateindentcharacter/)(char16_t) |  |
| static void [ValidateIndentSize](./validateindentsize/)(**int32_t**) |  |
| static void [ValidateNewLine](./validatenewline/)([String](../../system/string/)) |  |
| static void [ValidateNumber](./validatenumber/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ValidateProperty](./validateproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ValidateProperty](./validateproperty/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static void [ValidatePropertyAndValue](./validatepropertyandvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ValidatePropertyAndValue](./validatepropertyandvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static void [ValidatePropertyAndValue](./validatepropertyandvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ValidatePropertyAndValue](./validatepropertyandvalue/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>, [ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static void [ValidatePropertyNameLength](./validatepropertynamelength/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static void [ValidatePropertyNameLength](./validatepropertynamelength/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ValidateSingle](./validatesingle/)(**float**) |  |
| static void [ValidateValue](./validatevalue/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>) |  |
| static void [ValidateValue](./validatevalue/)([ReadOnlySpan](../../system/readonlyspan/)\<char16_t\>) |  |
| static void [WriteDateTimeOffsetTrimmed](./writedatetimeoffsettrimmed/)([Span](../../system/span/)\<**uint8_t**\>, [DateTimeOffset](../../system/datetimeoffset/), **int32_t**&) |  |
| static void [WriteDateTimeTrimmed](./writedatetimetrimmed/)([Span](../../system/span/)\<**uint8_t**\>, [DateTime](../../system/datetime/), **int32_t**&) |  |
| static void [WriteIndentation](./writeindentation/)([Span](../../system/span/)\<**uint8_t**\>, **int32_t**, **uint8_t**) |  |
| static T [WriteString](./writestring/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [JsonWriterHelper::WriteCallback](./writecallback/)\<T\>) |  |
## Fields

| Field | Description |
| --- | --- |
| static [LastAsciiCharacter](./lastasciicharacter/) |  |
## Typedefs

| Typedef | Description |
| --- | --- |
| [WriteCallback](./writecallback/) |  |
## See Also

* Namespace [System::Text::Json](../)
* Library [Aspose.Slides](../../)