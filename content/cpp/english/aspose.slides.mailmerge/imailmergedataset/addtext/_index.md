---
title: AddText()
second_title: Aspose.Slides for C++ API Reference
description: Adds a text field to the data set. The value replaces every placeholder {{fieldName}} on the slides and in the speaker notes of the template.
type: docs
weight: 1
url: /aspose.slides.mailmerge/imailmergedataset/addtext/
---
## IMailMergeDataSet::AddText(System::String, System::String) method


Adds a text field to the data set. The value replaces every placeholder **{{fieldName}}** on the slides and in the speaker notes of the template.

```cpp
virtual void Aspose::Slides::MailMerge::IMailMergeDataSet::AddText(System::String fieldName, System::String text)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | [System::String](../../../system/string/) | The name of the field, as written in the template placeholder without the curly braces. The name is case-insensitive. |
| text | [System::String](../../../system/string/) | The text that replaces the placeholder. An empty string removes the placeholder from the text. The text is inserted with the formatting of the first character of the placeholder. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *text*  is null. |
| ArgumentException | *fieldName*  is null, empty or consists only of white-space characters, or a field with the same name, compared case-insensitively, is already added to the data set. |

## Remarks



```cpp
auto source = System::MakeObject<MailMergeDataSource>();

auto dataSet = source->AddDataSet();
dataSet->AddText(u"title", u"Laptop X1");
dataSet->AddText(u"subtitle", System::String::Empty);

auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");
auto result = mailMerge->MergeToSinglePresentation(templatePres, source);

result->Save(u"laptop.pptx", SaveFormat::Pptx);
```

## See Also

* Class [String](../../../system/string/)
* Class [IMailMergeDataSet](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)