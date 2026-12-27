---
title: CompressImages()
second_title: Aspose.Slides for C++ API Reference
description: "Reduces the resolution of pictures in the presentation and deletes their cropped areas, similar to PowerPoint's \"Compress Pictures\" applied to all pictures. Pictures on slides, layout slides and master slides are processed, including pictures inside group shapes and picture fills of shapes."
type: docs
weight: 53
url: /aspose.slides.lowcode/compress/compressimages/
---
## Compress::CompressImages(System::SharedPtr\<IPresentation\>, Export::PicturesCompression) method


Reduces the resolution of pictures in the presentation and deletes their cropped areas, similar to PowerPoint's "Compress Pictures" applied to all pictures. Pictures on slides, layout slides and master slides are processed, including pictures inside group shapes and picture fills of shapes.

```cpp
static void Aspose::Slides::LowCode::Compress::CompressImages(System::SharedPtr<IPresentation> presentation, Export::PicturesCompression resolution)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| presentation | [System::SharedPtr](../../../system/sharedptr/)\<[IPresentation](../../../aspose.slides/ipresentation/)\> | The presentation to process. |
| resolution | [Export::PicturesCompression](../../../aspose.slides.export/picturescompression/) | Target resolution relative to the size at which each picture is displayed. [Aspose::Slides::Export::PicturesCompression::DocumentResolution](../../../aspose.slides.export/picturescompression/) leaves pictures unchanged. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *presentation*  is **null**. |

## Remarks



Pictures already at or below the target resolution are left unchanged; pictures are never upscaled.

Not processed: slide backgrounds, table cell fills, charts, [SmartArt](../../../aspose.slides.smartart/), GIF images (to preserve animation), SVG and metafile (EMF/WMF) images.

Cropped areas are removed permanently and cannot be restored in PowerPoint.


```cpp
auto pres = System::MakeObject<Presentation>(u"pres.pptx");
LowCode::Compress::CompressImages(pres, Export::PicturesCompression::Dpi150);

pres->Save(u"pres-out.pptx", SaveFormat::Pptx);
```

## See Also

* Enum [PicturesCompression](../../../aspose.slides.export/picturescompression/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPresentation](../../../aspose.slides/ipresentation/)
* Class [Compress](../)
* Namespace [Aspose::Slides::LowCode](../../)
* Library [Aspose.Slides](../../../)