---
title: EmbeddingLevel
second_title: Aspose.Slides for C++ API Reference
description: Represents the licensing rights for embedding the font.
type: docs
weight: 5786
url: /aspose.slides/embeddinglevel/
---
## EmbeddingLevel enum


Represents the licensing rights for embedding the font.

```cpp
enum class EmbeddingLevel : uint16_t
```

### Values

| Name | Value | Description |
| --- | --- | --- |
| Installable | n/a | [Fonts](../fonts/) with this setting indicate that they may be embedded and permanently installed on the remote system by an application. The user of the remote system acquires the identical rights, obligations and licenses for that font as the original purchaser of the font, and is subject to the same end-user license agreement, copyright, design patent, and/or trademark as was the original purchaser. |
| Restricted | n/a | [Fonts](../fonts/) that have only this bit set must not be modified, embedded or exchanged in any manner without first obtaining permission of the legal owner. |
| PreviewPrint | n/a | When this bit is set, the font may be embedded, and temporarily loaded on the remote system. Documents containing Preview & Print fonts must be opened "read-only;" no edits can be applied to the document. |
| Editable | n/a | When this bit is set, the font may be embedded but must only be installed temporarily on other systems. In contrast to Preview & Print fonts, documents containing Editable fonts may be opened for reading, editing is permitted, and changes may be saved. |
| NoSubsetting | n/a | When this bit is set, the font may not be subsetted prior to embedding. Other embedding restrictions specified in bits 0-3 and 9 also apply. |
| BitmapOnly | n/a | When this bit is set, only bitmaps contained in the font may be embedded. No outline data may be embedded. If there are no bitmaps available in the font, then the font is considered unembeddable and the embedding services will fail. |

## See Also

* Namespace [Aspose::Slides](../)
* Library [Aspose.Slides](../../)