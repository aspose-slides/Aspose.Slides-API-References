---
title: MergeToSinglePresentation()
second_title: Aspose.Slides for C++ API Reference
description: Creates a single presentation in which the slides of the template are repeated for every data set of the data source and filled with its data.
type: docs
weight: 14
url: /aspose.slides.mailmerge/mailmergeprocessor/mergetosinglepresentation/
---
## MailMergeProcessor::MergeToSinglePresentation(System::SharedPtr\<IPresentation\>, System::SharedPtr\<IMailMergeDataSource\>) method


Creates a single presentation in which the slides of the template are repeated for every data set of the data source and filled with its data.

```cpp
System::SharedPtr<IPresentation> Aspose::Slides::MailMerge::MailMergeProcessor::MergeToSinglePresentation(System::SharedPtr<IPresentation> template_, System::SharedPtr<IMailMergeDataSource> source) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| template | [System::SharedPtr](../../../system/sharedptr/)\<[IPresentation](../../../aspose.slides/ipresentation/)\> | The template presentation. It is not modified. |
| source | [System::SharedPtr](../../../system/sharedptr/)\<[IMailMergeDataSource](../../imailmergedatasource/)\> | The data to fill the template with. |

### Return Value

A new presentation that contains the template slides once for every data set, in the order of the data sets. The caller owns the presentation and must dispose it.

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *template*  or *source*  is null. |
| ArgumentException | *template*  contains no slides, or *source*  contains no data sets. |

## Remarks



```cpp
auto source = System::MakeObject<MailMergeDataSource>();

auto laptop = source->AddDataSet();
laptop->AddText(u"title", u"Laptop X1");
laptop->AddText(u"price", u"$999");

auto tablet = source->AddDataSet();
tablet->AddText(u"title", u"Tablet S2");
tablet->AddText(u"price", u"$499");

auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");
auto result = mailMerge->MergeToSinglePresentation(templatePres, source);

result->Save(u"catalog.pptx", SaveFormat::Pptx);
```

## MailMergeProcessor::MergeToSinglePresentation(System::SharedPtr\<IPresentation\>, System::SharedPtr\<System::IO::Stream\>) method


Reads the data from a stream and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. The supported data formats are described in [IMailMergeProcessor](../../imailmergeprocessor/).

```cpp
System::SharedPtr<IPresentation> Aspose::Slides::MailMerge::MailMergeProcessor::MergeToSinglePresentation(System::SharedPtr<IPresentation> template_, System::SharedPtr<System::IO::Stream> data) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| template | [System::SharedPtr](../../../system/sharedptr/)\<[IPresentation](../../../aspose.slides/ipresentation/)\> | The template presentation. It is not modified. |
| data | [System::SharedPtr](../../../system/sharedptr/)\<[System::IO::Stream](../../../system.io/stream/)\> | The stream with CSV, XLSX, JSON or XML data. The data is read from the current position. Streams that do not support seeking are supported. The stream is not closed. |

### Return Value

A new presentation that contains the template slides once for every data set, in the order of the data sets. The caller owns the presentation and must dispose it.

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *template*  or *data*  is null. |
| ArgumentException | *data*  does not support reading, or *template*  contains no slides. |
| NotSupportedException | The data format is not recognized. |
| InvalidDataException | The data does not follow the format. |

## Remarks



```cpp
auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto data = System::IO::File::OpenRead(u"products.xml");
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");
auto result = mailMerge->MergeToSinglePresentation(templatePres, data);

result->Save(u"catalog.pptx", SaveFormat::Pptx);
```

## MailMergeProcessor::MergeToSinglePresentation(System::SharedPtr\<IPresentation\>, System::String) method


Reads the data from a file and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. The supported data formats are described in [IMailMergeProcessor](../../imailmergeprocessor/).

```cpp
System::SharedPtr<IPresentation> Aspose::Slides::MailMerge::MailMergeProcessor::MergeToSinglePresentation(System::SharedPtr<IPresentation> template_, System::String dataPath) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| template | [System::SharedPtr](../../../system/sharedptr/)\<[IPresentation](../../../aspose.slides/ipresentation/)\> | The template presentation. It is not modified. |
| dataPath | [System::String](../../../system/string/) | The path to a CSV, XLSX, JSON or XML file. The format is detected by the file content, not by the extension. |

### Return Value

A new presentation that contains the template slides once for every data set, in the order of the data sets. The caller owns the presentation and must dispose it.

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *template*  is null. |
| ArgumentException | *dataPath*  is null or empty, or *template*  contains no slides. |
| FileNotFoundException | The file specified by *dataPath*  does not exist. |
| NotSupportedException | The data format is not recognized. |
| InvalidDataException | The data does not follow the format. |

## Remarks



```cpp
auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");
auto result = mailMerge->MergeToSinglePresentation(templatePres, u"products.json");

result->Save(u"catalog.pptx", SaveFormat::Pptx);
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IPresentation](../../../aspose.slides/ipresentation/)
* Class [IMailMergeDataSource](../../imailmergedatasource/)
* Class [MailMergeProcessor](../)
* Class [Stream](../../../system.io/stream/)
* Class [String](../../../system/string/)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)