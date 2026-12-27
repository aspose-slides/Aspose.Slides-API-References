---
title: MailMergedPresentationHandler
second_title: Aspose.Slides for C++ API Reference
description: "Represents the method that receives each presentation created by IMailMergeProcessor::MergeToMultiplePresentations(IPresentation, IMailMergeDataSource, MailMergedPresentationHandler). The handler is called once for every data set, after the presentation is filled with its data."
type: docs
weight: 105
url: /aspose.slides.mailmerge/mailmergedpresentationhandler/
---
## MailMergedPresentationHandler typedef


Represents the method that receives each presentation created by [IMailMergeProcessor::MergeToMultiplePresentations(IPresentation, IMailMergeDataSource, MailMergedPresentationHandler)](../). The handler is called once for every data set, after the presentation is filled with its data.

```cpp
using Aspose::Slides::MailMerge::MailMergedPresentationHandler = typedef System::MulticastDelegate<void(System::SharedPtr<Aspose::Slides::IPresentation>, System::SharedPtr<Aspose::Slides::MailMerge::IMailMergedPresentationArgs>)>
```

## Remarks



The presentation is owned by the mail merge and is disposed as soon as the handler returns. Save it or copy the required data inside the handler. Do not keep a reference to the presentation after the handler returns and do not dispose it.

The handler is called on the calling thread, one presentation at a time, in the order of the data sets in the data source. Only one created presentation is kept in memory at a time.

An exception thrown by the handler stops the mail merge and is passed to the caller unchanged. The presentations already passed to the handler are not affected; the remaining data sets are not processed.


```cpp
System::String outputFolder = u"output";
System::IO::Directory::CreateDirectory_(outputFolder);

auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");

mailMerge->MergeToMultiplePresentations(templatePres, u"products.json",
    [outputFolder](System::SharedPtr<IPresentation> presentation, System::SharedPtr<IMailMergedPresentationArgs> args)
    {
        System::String path = System::IO::Path::Combine(outputFolder, System::String(u"product_") + (args->get_Index() + 1) + u".pptx");
        presentation->Save(path, SaveFormat::Pptx);
    });
```

## See Also

* Namespace [Aspose::Slides::MailMerge](../)
* Library [Aspose.Slides](../../)