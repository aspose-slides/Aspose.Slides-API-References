---
title: EscapeString()
second_title: Aspose.Slides for C++ API Reference
description: "JsonWriterHelper::EscapeString() method"
type: docs
weight: 235
url: /system.text.json/jsonwriterhelper/escapestring/
---
## JsonWriterHelper::EscapeString(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t, System::SharedPtr\<Encodings::Web::JavaScriptEncoder\>, int32_t&) method




```cpp
static void System::Text::Json::JsonWriterHelper::EscapeString(ReadOnlySpan<uint8_t> value, Span<uint8_t> destination, int32_t indexOfFirstByteToEscape, System::SharedPtr<Encodings::Web::JavaScriptEncoder> encoder, int32_t &written)
```

## JsonWriterHelper::EscapeString(ReadOnlySpan\<uint8_t\>, Span\<uint8_t\>, int32_t, System::SharedPtr\<Encodings::Web::JavaScriptEncoder\>, int32_t&, int32_t&, bool) method




```cpp
static void System::Text::Json::JsonWriterHelper::EscapeString(ReadOnlySpan<uint8_t> value, Span<uint8_t> destination, int32_t indexOfFirstByteToEscape, System::SharedPtr<Encodings::Web::JavaScriptEncoder> encoder, int32_t &consumed, int32_t &written, bool isFinalBlock=1)
```

## JsonWriterHelper::EscapeString(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t, System::SharedPtr\<Encodings::Web::JavaScriptEncoder\>, int32_t&) method




```cpp
static void System::Text::Json::JsonWriterHelper::EscapeString(ReadOnlySpan<char16_t> value, Span<char16_t> destination, int32_t indexOfFirstByteToEscape, System::SharedPtr<Encodings::Web::JavaScriptEncoder> encoder, int32_t &written)
```

## JsonWriterHelper::EscapeString(ReadOnlySpan\<char16_t\>, Span\<char16_t\>, int32_t, System::SharedPtr\<Encodings::Web::JavaScriptEncoder\>, int32_t&, int32_t&, bool) method




```cpp
static void System::Text::Json::JsonWriterHelper::EscapeString(ReadOnlySpan<char16_t> value, Span<char16_t> destination, int32_t indexOfFirstByteToEscape, System::SharedPtr<Encodings::Web::JavaScriptEncoder> encoder, int32_t &consumed, int32_t &written, bool isFinalBlock=1)
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [JavaScriptEncoder](../../../system.text.encodings.web/javascriptencoder/)
* Class [JsonWriterHelper](../)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Slides](../../../)