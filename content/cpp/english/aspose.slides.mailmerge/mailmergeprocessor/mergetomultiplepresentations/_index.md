---
title: MergeToMultiplePresentations()
second_title: Aspose.Slides for C++ API Reference
description: Creates a separate presentation for every data set of the data source, fills it with the data and passes it to the handler. See MailMergedPresentationHandler for the rules the handler must follow.
type: docs
weight: 27
url: /aspose.slides.mailmerge/mailmergeprocessor/mergetomultiplepresentations/
---
## MailMergeProcessor::MergeToMultiplePresentations(System::SharedPtr\<IPresentation\>, System::SharedPtr\<IMailMergeDataSource\>, MailMergedPresentationHandler) method


Creates a separate presentation for every data set of the data source, fills it with the data and passes it to the handler. See [MailMergedPresentationHandler](../../mailmergedpresentationhandler/) for the rules the handler must follow.

```cpp
void Aspose::Slides::MailMerge::MailMergeProcessor::MergeToMultiplePresentations(System::SharedPtr<IPresentation> template_, System::SharedPtr<IMailMergeDataSource> source, MailMergedPresentationHandler handler) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| template | [System::SharedPtr](../../../system/sharedptr/)\<[IPresentation](../../../aspose.slides/ipresentation/)\> | The template presentation. It is not modified. |
| source | [System::SharedPtr](../../../system/sharedptr/)\<[IMailMergeDataSource](../../imailmergedatasource/)\> | The data to fill the template with. |
| handler | [MailMergedPresentationHandler](../../mailmergedpresentationhandler/) | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *template* , *source*  or *handler*  is null. |
| ArgumentException | *template*  contains no slides, or *source*  contains no data sets. |

## Remarks



```cpp
auto source = System::MakeObject<MailMergeDataSource>();
source->AddDataSet()->AddText(u"title", u"Laptop X1");
source->AddDataSet()->AddText(u"title", u"Tablet S2");

auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");

mailMerge->MergeToMultiplePresentations(templatePres, source,
    [](System::SharedPtr<IPresentation> presentation, System::SharedPtr<IMailMergedPresentationArgs> args)
    {
        presentation->Save(args->get_DataSet()->GetText(u"title") + u".pptx", SaveFormat::Pptx);
    });
```

## MailMergeProcessor::MergeToMultiplePresentations(System::SharedPtr\<IPresentation\>, System::SharedPtr\<System::IO::Stream\>, MailMergedPresentationHandler) method


Reads the data from a stream, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [IMailMergeProcessor](../../imailmergeprocessor/). See [MailMergedPresentationHandler](../../mailmergedpresentationhandler/) for the rules the handler must follow.

```cpp
void Aspose::Slides::MailMerge::MailMergeProcessor::MergeToMultiplePresentations(System::SharedPtr<IPresentation> template_, System::SharedPtr<System::IO::Stream> data, MailMergedPresentationHandler handler) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| template | [System::SharedPtr](../../../system/sharedptr/)\<[IPresentation](../../../aspose.slides/ipresentation/)\> | The template presentation. It is not modified. |
| data | [System::SharedPtr](../../../system/sharedptr/)\<[System::IO::Stream](../../../system.io/stream/)\> | The stream with CSV, XLSX, JSON or XML data. The data is read from the current position. Streams that do not support seeking are supported. The stream is not closed. |
| handler | [MailMergedPresentationHandler](../../mailmergedpresentationhandler/) | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *template* , *data*  or *handler*  is null. |
| ArgumentException | *data*  does not support reading, or *template*  contains no slides. |
| NotSupportedException | The data format is not recognized. |
| InvalidDataException | The data does not follow the format. |

## Remarks



```cpp
auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto data = System::IO::File::OpenRead(u"products.xlsx");
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");

mailMerge->MergeToMultiplePresentations(templatePres, data,
    [](System::SharedPtr<IPresentation> presentation, System::SharedPtr<IMailMergedPresentationArgs> args)
    {
        presentation->Save(System::String(u"product_") + (args->get_Index() + 1) + u".pptx", SaveFormat::Pptx);
    });
```

## MailMergeProcessor::MergeToMultiplePresentations(System::SharedPtr\<IPresentation\>, System::String, MailMergedPresentationHandler) method


Reads the data from a file, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [IMailMergeProcessor](../../imailmergeprocessor/). See [MailMergedPresentationHandler](../../mailmergedpresentationhandler/) for the rules the handler must follow.

```cpp
void Aspose::Slides::MailMerge::MailMergeProcessor::MergeToMultiplePresentations(System::SharedPtr<IPresentation> template_, System::String dataPath, MailMergedPresentationHandler handler) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| template | [System::SharedPtr](../../../system/sharedptr/)\<[IPresentation](../../../aspose.slides/ipresentation/)\> | The template presentation. It is not modified. |
| dataPath | [System::String](../../../system/string/) | The path to a CSV, XLSX, JSON or XML file. The format is detected by the file content, not by the extension. |
| handler | [MailMergedPresentationHandler](../../mailmergedpresentationhandler/) | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | *template*  or *handler*  is null. |
| ArgumentException | *dataPath*  is null or empty, or *template*  contains no slides. |
| FileNotFoundException | The file specified by *dataPath*  does not exist. |
| NotSupportedException | The data format is not recognized. |
| InvalidDataException | The data does not follow the format. |

## Remarks



```cpp
auto mailMerge = System::MakeObject<MailMergeProcessor>();
auto templatePres = System::MakeObject<Presentation>(u"template.pptx");

mailMerge->MergeToMultiplePresentations(templatePres, u"products.csv",
    [](System::SharedPtr<IPresentation> presentation, System::SharedPtr<IMailMergedPresentationArgs> args)
    {
        presentation->Save(System::String(u"product_") + (args->get_Index() + 1) + u".pptx", SaveFormat::Pptx);
    });
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [MailMergedPresentationHandler](../../mailmergedpresentationhandler/)
* Class [IPresentation](../../../aspose.slides/ipresentation/)
* Class [IMailMergeDataSource](../../imailmergedatasource/)
* Class [MailMergeProcessor](../)
* Class [Stream](../../../system.io/stream/)
* Class [String](../../../system/string/)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)