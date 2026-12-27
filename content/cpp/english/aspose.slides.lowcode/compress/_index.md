---
title: Compress
second_title: Aspose.Slides for C++ API Reference
description: Represents a group of methods intended to compress Presentation.
type: docs
weight: 14
url: /aspose.slides.lowcode/compress/
---
## Compress class


Represents a group of methods intended to compress [Presentation](../../aspose.slides/presentation/).

```cpp
class Compress
```

## Methods

| Method | Description |
| --- | --- |
|  [Compress](./compress/)() |  |
| static void [CompressEmbeddedFonts](./compressembeddedfonts/)([System::SharedPtr](../../system/sharedptr/)\<[Presentation](../../aspose.slides/presentation/)\>) | Makes compression of the [Presentation](../../aspose.slides/presentation/) by removing unused characters from embedded fonts. |
| static void [CompressImages](./compressimages/)([System::SharedPtr](../../system/sharedptr/)\<[IPresentation](../../aspose.slides/ipresentation/)\>, [Export::PicturesCompression](../../aspose.slides.export/picturescompression/)) | Reduces the resolution of pictures in the presentation and deletes their cropped areas, similar to PowerPoint's "Compress Pictures" applied to all pictures. Pictures on slides, layout slides and master slides are processed, including pictures inside group shapes and picture fills of shapes. |
| static void [CompressPresentation](./compresspresentation/)([System::SharedPtr](../../system/sharedptr/)\<[Presentation](../../aspose.slides/presentation/)\>) | Reduces the size of a presentation by applying all available compression steps: <ul><li>Removes unused master slides [Compress::RemoveUnusedMasterSlides](./removeunusedmasterslides/).</li><li>Removes unused layout slides [Compress::RemoveUnusedLayoutSlides](./removeunusedlayoutslides/).</li><li>Keeps only the glyphs actually used in embedded fonts [Compress::CompressEmbeddedFonts](./compressembeddedfonts/).</li><li>Reduces picture resolution to 150 DPI and deletes cropped areas of pictures [Compress::CompressImages](./compressimages/).</li></ul> |
| static void [RemoveUnusedLayoutSlides](./removeunusedlayoutslides/)([System::SharedPtr](../../system/sharedptr/)\<[Presentation](../../aspose.slides/presentation/)\>) | Makes compression of the [Presentation](../../aspose.slides/presentation/) by removing unused layout slides. |
| static void [RemoveUnusedMasterSlides](./removeunusedmasterslides/)([System::SharedPtr](../../system/sharedptr/)\<[Presentation](../../aspose.slides/presentation/)\>) | Makes compression of the [Presentation](../../aspose.slides/presentation/) by removing unused master slides. |
## Remarks



```cpp
auto pres = System::MakeObject<Presentation>(u"pres.pptx");
LowCode::Compress::RemoveUnusedMasterSlides(pres);
pres->Save(u"pres-out.pptx", SaveFormat::Pptx);
```

## See Also

* Namespace [Aspose::Slides::LowCode](../)
* Library [Aspose.Slides](../../)