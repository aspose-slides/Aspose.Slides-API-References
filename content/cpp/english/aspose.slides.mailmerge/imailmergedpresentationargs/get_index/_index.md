---
title: get_Index()
second_title: Aspose.Slides for C++ API Reference
description: Gets the zero-based index of the data set that was used to create the presentation. The index matches the position of the data set in the data source and the order in which the presentations are created.
type: docs
weight: 1
url: /aspose.slides.mailmerge/imailmergedpresentationargs/get_index/
---
## IMailMergedPresentationArgs::get_Index() method


Gets the zero-based index of the data set that was used to create the presentation. The index matches the position of the data set in the data source and the order in which the presentations are created.

```cpp
virtual int32_t Aspose::Slides::MailMerge::IMailMergedPresentationArgs::get_Index()=0
```

## Remarks


** auto mailMerge = [System::MakeObject\<MailMergeProcessor\>()](../../../system/makeobject/); auto templatePres = [System::MakeObject\<Presentation\>](../../../system/makeobject/)(u"template.pptx");**

**mailMerge-\>MergeToMultiplePresentations(templatePres, u"products.csv", \[\]([System::SharedPtr\<IPresentation\>](../../../system/sharedptr/) presentation, [System::SharedPtr\<IMailMergedPresentationArgs\>](../../../system/sharedptr/) args) { presentation-\>Save([System::String](../../../system/string/)(u"product_") + (args-\>[get_Index()](./) + 1) + u".pptx", SaveFormat::Pptx); }); **
## See Also

* Class [IMailMergedPresentationArgs](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)