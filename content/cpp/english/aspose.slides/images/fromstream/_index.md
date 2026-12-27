---
title: FromStream()
second_title: Aspose.Slides for C++ API Reference
description: Create an image from the stream.
type: docs
weight: 14
url: /aspose.slides/images/fromstream/
---
## Images::FromStream(System::SharedPtr\<System::IO::Stream\>) method


Create an image from the stream.

```cpp
static System::SharedPtr<IImage> Aspose::Slides::Images::FromStream(System::SharedPtr<System::IO::Stream> stream)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| stream | [System::SharedPtr](../../../system/sharedptr/)\<[System::IO::Stream](../../../system.io/stream/)\> | The stream. |

### Return Value

The image.

## Images::FromStream(System::SharedPtr\<System::IO::Stream\>, bool) method


Create an image from the stream.

```cpp
static System::SharedPtr<IImage> Aspose::Slides::Images::FromStream(System::SharedPtr<System::IO::Stream> stream, bool useEmbeddedColorManagement)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| stream | [System::SharedPtr](../../../system/sharedptr/)\<[System::IO::Stream](../../../system.io/stream/)\> | The stream. |
| useEmbeddedColorManagement | **bool** | A value indicating whether the use embedded color management flag is set. |

### Return Value

The image.

## Images::FromStream(System::SharedPtr\<System::IO::Stream\>, bool, bool) method


Create an image from the stream.

```cpp
static System::SharedPtr<IImage> Aspose::Slides::Images::FromStream(System::SharedPtr<System::IO::Stream> stream, bool useEmbeddedColorManagement, bool validateImageData)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| stream | [System::SharedPtr](../../../system/sharedptr/)\<[System::IO::Stream](../../../system.io/stream/)\> | The stream. |
| useEmbeddedColorManagement | **bool** | A value indicating whether the use embedded color management flag is set. |
| validateImageData | **bool** | A value indicating whether the validate image data flag is set. |

### Return Value

The image.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IImage](../../iimage/)
* Class [Stream](../../../system.io/stream/)
* Class [Images](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)