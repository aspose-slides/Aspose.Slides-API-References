---
title: CompressPresentation()
second_title: Aspose.Slides for C++ API Reference
description: "Reduces the size of a presentation by applying all available compression steps:"
type: docs
weight: 1
url: /aspose.slides.lowcode/compress/compresspresentation/
---
## Compress::CompressPresentation(System::SharedPtr\<Presentation\>) method


Reduces the size of a presentation by applying all available compression steps: * Removes unused master slides [Compress::RemoveUnusedMasterSlides](../removeunusedmasterslides/).
* Removes unused layout slides [Compress::RemoveUnusedLayoutSlides](../removeunusedlayoutslides/).
* Keeps only the glyphs actually used in embedded fonts [Compress::CompressEmbeddedFonts](../compressembeddedfonts/).
* Reduces picture resolution to 150 DPI and deletes cropped areas of pictures [Compress::CompressImages](../compressimages/).

```cpp
static void Aspose::Slides::LowCode::Compress::CompressPresentation(System::SharedPtr<Presentation> presentation)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| presentation | [System::SharedPtr](../../../system/sharedptr/)\<[Presentation](../../../aspose.slides/presentation/)\> | The presentation to compress. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *presentation*  is **null**. |

## Remarks



To customize compression, for example to use a different picture resolution or to skip a step, call the methods listed above individually instead of this one. Cropped areas of pictures are removed permanently and cannot be restored in PowerPoint. 


```cpp
auto pres = System::MakeObject<Presentation>(u"pres.pptx");
LowCode::Compress::CompressPresentation(pres);

pres->Save(u"pres-out.pptx", SaveFormat::Pptx);
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Presentation](../../../aspose.slides/presentation/)
* Class [Compress](../)
* Namespace [Aspose::Slides::LowCode](../../)
* Library [Aspose.Slides](../../../)