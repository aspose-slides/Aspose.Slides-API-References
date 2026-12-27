---
title: idx_get()
second_title: Aspose.Slides for C++ API Reference
description: Gets the data set at the specified index.
type: docs
weight: 14
url: /aspose.slides.mailmerge/imailmergedatasource/idx_get/
---
## IMailMergeDataSource::idx_get(int32_t) method


Gets the data set at the specified index.

```cpp
virtual System::SharedPtr<IMailMergeDataSet> Aspose::Slides::MailMerge::IMailMergeDataSource::idx_get(int32_t index)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| index | **int32_t** | The zero-based index of the data set. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentOutOfRangeException | *index*  is less than zero, or equal to or greater than [IMailMergeDataSource::get_Count](../get_count/). |

## Remarks



The data set at the specified index.


```cpp
auto source = System::MakeObject<MailMergeDataSource>();
source->AddDataSet()->AddText(u"title", u"Laptop X1");
source->AddDataSet()->AddText(u"title", u"Tablet S2");

for (int32_t i = 0; i < source->get_Count(); i++)
{
    System::Console::WriteLine(source->idx_get(i)->GetText(u"title"));
}

auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");
auto result = mailMerge->MergeToSinglePresentation(templatePres, source);

result->Save(u"catalog.pptx", SaveFormat::Pptx);
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IMailMergeDataSet](../../imailmergedataset/)
* Class [IMailMergeDataSource](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)