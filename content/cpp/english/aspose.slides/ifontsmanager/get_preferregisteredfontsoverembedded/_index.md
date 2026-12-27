---
title: get_PreferRegisteredFontsOverEmbedded()
second_title: Aspose.Slides for C++ API Reference
description: Specifies whether registered fonts should be preferred over embedded fonts with the same font name and style. When enabled, matching embedded fonts are temporarily replaced with corresponding registered fonts during export.
type: docs
weight: 53
url: /aspose.slides/ifontsmanager/get_preferregisteredfontsoverembedded/
---
## IFontsManager::get_PreferRegisteredFontsOverEmbedded() method


Specifies whether registered fonts should be preferred over embedded fonts with the same font name and style. When enabled, matching embedded fonts are temporarily replaced with corresponding registered fonts during export.

```cpp
virtual bool Aspose::Slides::IFontsManager::get_PreferRegisteredFontsOverEmbedded()=0
```

## Remarks


Default is **false**. 


```cpp
System::SharedPtr<Presentation> pres = System::MakeObject<Presentation>(u"SomePresentation.pptx");
pres->get_FontsManager()->set_PreferRegisteredFontsOverEmbedded(true);
pres->Save(u"Presentation-out.pdf", SaveFormat::Pdf);
```

## See Also

* Class [IFontsManager](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)