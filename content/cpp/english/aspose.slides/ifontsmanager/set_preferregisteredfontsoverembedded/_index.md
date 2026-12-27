---
title: set_PreferRegisteredFontsOverEmbedded()
second_title: Aspose.Slides for C++ API Reference
description: Specifies whether registered fonts should be preferred over embedded fonts with the same font name and style. When enabled, matching embedded fonts are temporarily replaced with corresponding registered fonts during export.
type: docs
weight: 66
url: /aspose.slides/ifontsmanager/set_preferregisteredfontsoverembedded/
---
## IFontsManager::set_PreferRegisteredFontsOverEmbedded(bool) method


Specifies whether registered fonts should be preferred over embedded fonts with the same font name and style. When enabled, matching embedded fonts are temporarily replaced with corresponding registered fonts during export.

```cpp
virtual void Aspose::Slides::IFontsManager::set_PreferRegisteredFontsOverEmbedded(bool value)=0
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