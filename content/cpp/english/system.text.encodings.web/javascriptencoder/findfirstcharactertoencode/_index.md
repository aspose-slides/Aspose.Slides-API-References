---
title: FindFirstCharacterToEncode()
second_title: Aspose.Slides for C++ API Reference
description: Finds the index of the first UTF-16 character that needs to be escaped.
type: docs
weight: 27
url: /system.text.encodings.web/javascriptencoder/findfirstcharactertoencode/
---
## JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t \*, int32_t) const method


Finds the index of the first UTF-16 character that needs to be escaped.

```cpp
int32_t System::Text::Encodings::Web::JavaScriptEncoder::FindFirstCharacterToEncode(const char16_t *text, int32_t textLength) const
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| text | const char16_t \* | The UTF-16 text to scan. |
| textLength | **int32_t** | The number of characters in **text**. |

### Return Value

[Index](../../../system/index/) of the first character requiring escaping, or -1 if none.

## See Also

* Class [JavaScriptEncoder](../)
* Namespace [System::Text::Encodings::Web](../../)
* Library [Aspose.Slides](../../../)