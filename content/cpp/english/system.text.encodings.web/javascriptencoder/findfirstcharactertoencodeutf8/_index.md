---
title: FindFirstCharacterToEncodeUtf8()
second_title: Aspose.Slides for C++ API Reference
description: Finds the index of the first UTF-8 byte that needs to be escaped.
type: docs
weight: 14
url: /system.text.encodings.web/javascriptencoder/findfirstcharactertoencodeutf8/
---
## JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan\<uint8_t\>) const method


Finds the index of the first UTF-8 byte that needs to be escaped.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncodeUtf8(ReadOnlySpan<uint8_t> utf8Text) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| utf8Text | [ReadOnlySpan](../../../system/readonlyspan/)\<**uint8_t**\> | The UTF-8 text to scan. |

### Return Value

[Index](../../../system/index/) of the first byte requiring escaping, or -1 if none.

## See Also

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Slides](../../../)