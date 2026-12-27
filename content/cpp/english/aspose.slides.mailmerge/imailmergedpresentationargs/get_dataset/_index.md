---
title: get_DataSet()
second_title: Aspose.Slides for C++ API Reference
description: Gets the data set that was used to fill the presentation.
type: docs
weight: 14
url: /aspose.slides.mailmerge/imailmergedpresentationargs/get_dataset/
---
## IMailMergedPresentationArgs::get_DataSet() method


Gets the data set that was used to fill the presentation.

```cpp
virtual System::SharedPtr<IMailMergeDataSet> Aspose::Slides::MailMerge::IMailMergedPresentationArgs::get_DataSet()=0
```

## Remarks


The presentation is already filled when the handler is called, so changes made to the data set at this point do not affect it. When the data is read from a file or a stream, the data set contains the values parsed from it. 


```cpp
auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");

mailMerge->MergeToMultiplePresentations(templatePres, u"products.xlsx",
    [](System::SharedPtr<IPresentation> presentation, System::SharedPtr<IMailMergedPresentationArgs> args)
    {
        System::String title = args->get_DataSet()->GetText(u"title");
        System::String fileName = title != nullptr ? title : System::String(u"product_") + (args->get_Index() + 1);
        presentation->Save(fileName + u".pptx", SaveFormat::Pptx);
    });
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IMailMergeDataSet](../../imailmergedataset/)
* Class [IMailMergedPresentationArgs](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)