---
title: get_Count()
second_title: Aspose.Slides for C++ API Reference
description: Gets the number of data sets in the data source.
type: docs
weight: 1
url: /aspose.slides.mailmerge/imailmergedatasource/get_count/
---
## IMailMergeDataSource::get_Count() method


Gets the number of data sets in the data source.

```cpp
virtual int32_t Aspose::Slides::MailMerge::IMailMergeDataSource::get_Count()=0
```

## Remarks


** auto source = [System::MakeObject\<MailMergeDataSource\>()](../../../system/makeobject/); source-\>[AddDataSet()](../adddataset/)-\>AddText(u"title", u"Laptop X1"); source-\>[AddDataSet()](../adddataset/)-\>AddText(u"title", u"Tablet S2");**

**[System::Console::WriteLine](../../../system/console/writeline/)([System::String](../../../system/string/)(u"Presentations to create: ") + source-\>[get_Count()](./));**

**auto mailMerge = [System::MakeObject\<MailMergeProcessor\>()](../../../system/makeobject/); auto templatePres = [System::MakeObject\<Presentation\>](../../../system/makeobject/)(u"template.pptx");**

**mailMerge-\>MergeToMultiplePresentations(templatePres, source, \[\]([System::SharedPtr\<IPresentation\>](../../../system/sharedptr/) presentation, [System::SharedPtr\<IMailMergedPresentationArgs\>](../../../system/sharedptr/) args) { presentation-\>Save([System::String](../../../system/string/)(u"product_") + (args-\>get_Index() + 1) + u".pptx", SaveFormat::Pptx); }); **
## See Also

* Class [IMailMergeDataSource](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)