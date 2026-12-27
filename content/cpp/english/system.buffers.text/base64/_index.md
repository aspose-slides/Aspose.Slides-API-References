---
title: Base64
second_title: Aspose.Slides for C++ API Reference
description: Provides methods for converting between binary data and UTF-8 encoded text in base-64 format.
type: docs
weight: 1
url: /system.buffers.text/base64/
---
## Base64 class


Provides methods for converting between binary data and UTF-8 encoded text in base-64 format.

```cpp
class Base64
```

## Methods

| Method | Description |
| --- | --- |
| static [OperationStatus](../../system.buffers/operationstatus/) [DecodeFromUtf8](./decodefromutf8/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, **int32_t**&) | Decodes UTF-8 encoded base-64 text into a span of bytes. |
| static [OperationStatus](../../system.buffers/operationstatus/) [DecodeFromUtf8InPlace](./decodefromutf8inplace/)([Span](../../system/span/)\<**uint8_t**\>, **int32_t**&) | Decodes UTF-8 encoded base-64 text in place. |
| static [OperationStatus](../../system.buffers/operationstatus/) [EncodeToUtf8](./encodetoutf8/)([ReadOnlySpan](../../system/readonlyspan/)\<**uint8_t**\>, [Span](../../system/span/)\<**uint8_t**\>, **int32_t**&, **int32_t**&) | Encodes the span of bytes into UTF-8 encoded base-64 text. |
| static **int32_t** [GetMaxDecodedFromUtf8Length](./getmaxdecodedfromutf8length/)(**int32_t**) | Gets the maximum number of bytes produced by decoding the specified number of UTF-8 base-64 bytes. |
| static **int32_t** [GetMaxEncodedToUtf8Length](./getmaxencodedtoutf8length/)(**int32_t**) | Gets the maximum number of UTF-8 bytes produced by encoding the specified number of bytes. |
## See Also

* Namespace [System::Buffers::Text](../)
* Library [Aspose.Slides](../../)