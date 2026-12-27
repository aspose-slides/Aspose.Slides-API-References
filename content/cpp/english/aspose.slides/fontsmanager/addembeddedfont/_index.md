---
title: AddEmbeddedFont()
second_title: Aspose.Slides for C++ API Reference
description: Adds the embedded font
type: docs
weight: 131
url: /aspose.slides/fontsmanager/addembeddedfont/
---
## FontsManager::AddEmbeddedFont(System::SharedPtr\<Aspose::Slides::IFontData\>, Aspose::Slides::Export::EmbedFontCharacters) method


Adds the embedded font

```cpp
void Aspose::Slides::FontsManager::AddEmbeddedFont(System::SharedPtr<Aspose::Slides::IFontData> fontData, Aspose::Slides::Export::EmbedFontCharacters embedFontRule) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| fontData | [System::SharedPtr](../../../system/sharedptr/)\<[Aspose::Slides::IFontData](../../ifontdata/)\> | The font data. |
| embedFontRule | [Aspose::Slides::Export::EmbedFontCharacters](../../../aspose.slides.export/embedfontcharacters/) | The embed font rule. |

### Exceptions

| Exception | Description |
| --- | --- |
| [System::ArgumentException](../../../system/argumentexception/) | An ArgumentException can be thrown if font data is null or this font is already embedded |

## Remarks


Keep in mind when copying any fonts that most fonts are copyrighted. First locate the license of a font before hand and verify they can be freely transferred to another machine.


## FontsManager::AddEmbeddedFont(System::ArrayPtr\<uint8_t\>, Aspose::Slides::Export::EmbedFontCharacters) method


Adds the embedded font

```cpp
void Aspose::Slides::FontsManager::AddEmbeddedFont(System::ArrayPtr<uint8_t> fontData, Aspose::Slides::Export::EmbedFontCharacters embedFontRule) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| fontData | [System::ArrayPtr](../../../system/arrayptr/)\<**uint8_t**\> | The array of byte items. |
| embedFontRule | [Aspose::Slides::Export::EmbedFontCharacters](../../../aspose.slides.export/embedfontcharacters/) | The embed font rule. |

### Exceptions

| Exception | Description |
| --- | --- |
| [System::ArgumentException](../../../system/argumentexception/) | An ArgumentException can be thrown if font data is null or this font is already embedded |

## Remarks


Keep in mind when copying any fonts that most fonts are copyrighted. First locate the license of a font before hand and verify they can be freely transferred to another machine.


## See Also

* Enum [EmbedFontCharacters](../../../aspose.slides.export/embedfontcharacters/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [IFontData](../../ifontdata/)
* Class [FontsManager](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)