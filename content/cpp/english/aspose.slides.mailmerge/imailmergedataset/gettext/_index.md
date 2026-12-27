---
title: GetText()
second_title: Aspose.Slides for C++ API Reference
description: Gets the value of a text field of the data set.
type: docs
weight: 14
url: /aspose.slides.mailmerge/imailmergedataset/gettext/
---
## IMailMergeDataSet::GetText(System::String) method


Gets the value of a text field of the data set.

```cpp
virtual System::String Aspose::Slides::MailMerge::IMailMergeDataSet::GetText(System::String fieldName)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | [System::String](../../../system/string/) | The name of the field. The name is case-insensitive. |

### Return Value

The value of the field, or null if the data set has no text field with the specified name or *fieldName*  is null.
## Remarks



```cpp
auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");

mailMerge->MergeToMultiplePresentations(templatePres, u"products.json",
    [](System::SharedPtr<IPresentation> presentation, System::SharedPtr<IMailMergedPresentationArgs> args)
    {
        System::String title = args->get_DataSet()->GetText(u"title");
        System::String fileName = title != nullptr ? title : System::String(u"product_") + (args->get_Index() + 1);
        presentation->Save(fileName + u".pptx", SaveFormat::Pptx);
    });
```

## See Also

* Class [String](../../../system/string/)
* Class [IMailMergeDataSet](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)