---
title: ReplaceImage()
second_title: Aspose.Slides for C++ API Reference
description: Replaces image data.
type: docs
weight: 118
url: /aspose.slides/ppimage/replaceimage/
---
## PPImage::ReplaceImage(System::ArrayPtr\<uint8_t\>) method


Replaces image data.

```cpp
void Aspose::Slides::PPImage::ReplaceImage(System::ArrayPtr<uint8_t> newImageData) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| newImageData | [System::ArrayPtr](../../../system/arrayptr/)\<**uint8_t**\> | The new image's data. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | When newImageData parameter is null. |


## PPImage::ReplaceImage(System::SharedPtr\<Aspose::Slides::IImage\>) method


Replaces image data. Attention: when Image is metafile - it will be rasterized. Use ReplaceImage(byte\[\]) instead

```cpp
void Aspose::Slides::PPImage::ReplaceImage(System::SharedPtr<Aspose::Slides::IImage> newImage) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| newImage | [System::SharedPtr](../../../system/sharedptr/)\<[Aspose::Slides::IImage](../../iimage/)\> | The new image. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | When newImage parameter is null. |


## PPImage::ReplaceImage(System::SharedPtr\<Aspose::Slides::IPPImage\>) method


Replaces image data.

```cpp
void Aspose::Slides::PPImage::ReplaceImage(System::SharedPtr<Aspose::Slides::IPPImage> newImage) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| newImage | [System::SharedPtr](../../../system/sharedptr/)\<[Aspose::Slides::IPPImage](../../ippimage/)\> | The new [IPPImage](../../ippimage/). |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | When newImage parameter is null. |


## See Also

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [PPImage](../)
* Class [IImage](../../iimage/)
* Class [IPPImage](../../ippimage/)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)