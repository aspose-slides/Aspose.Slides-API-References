---
title: AddDataSet()
second_title: Aspose.Slides for C++ API Reference
description: Creates a new empty data set and adds it to the end of the data source.
type: docs
weight: 40
url: /aspose.slides.mailmerge/mailmergedatasource/adddataset/
---
## MailMergeDataSource::AddDataSet() method


Creates a new empty data set and adds it to the end of the data source.

```cpp
System::SharedPtr<IMailMergeDataSet> Aspose::Slides::MailMerge::MailMergeDataSource::AddDataSet() override
```


### Return Value

The created data set. Use it to add the field values.
## Remarks



```cpp
auto source = System::MakeObject<MailMergeDataSource>();

auto laptop = source->AddDataSet();
laptop->AddText(u"title", u"Laptop X1");
laptop->AddText(u"price", u"$999");

auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");
auto result = mailMerge->MergeToSinglePresentation(templatePres, source);

result->Save(u"laptop.pptx", SaveFormat::Pptx);
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IMailMergeDataSet](../../imailmergedataset/)
* Class [MailMergeDataSource](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)