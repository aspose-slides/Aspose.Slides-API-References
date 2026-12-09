---
title: MailMergeDataSource class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.mail_merge/mailmergedatasource/
---


## MailMergeDataSource class

Represents the data of a mail merge: an ordered collection of data sets, each of which fills one copy
             of the template.

The MailMergeDataSource type exposes the following members:

## Constructors

| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/slides/python-net/aspose.slides.mail_merge/mailmergedatasource/__init__/#) | Initializes a new empty instance of the **MailMergeDataSource** class.<br/>             Use **Aspose.Slides.MailMerge.MailMergeDataSource.AddDataSet** to add data sets. |

## Properties

| Property | Description |
| :- | :- |
| [`count`](/slides/python-net/aspose.slides.mail_merge/mailmergedatasource/count/) | Gets the number of data sets in the data source. |

Gets the data set at the specified index.

## Indexer

| Name | Description |
| :- | :- |
| [`[index]`](/slides/python-net/aspose.slides.mail_merge/mailmergedatasource/__getitem__/) | The zero-based index of the data set. |

## Methods

| Method | Description |
| :- | :- |
| [`add_data_set(self)`](/slides/python-net/aspose.slides.mail_merge/mailmergedatasource/add_data_set/#) | Creates a new empty data set and adds it to the end of the data source. |


### Remarks

The order of the data sets defines the order of the result: the order of the slide
             groups in **Aspose.Slides.MailMerge.IMailMergeProcessor.MergeToSinglePresentation(Aspose.Slides.IPresentation,Aspose.Slides.MailMerg**
             and the order of the presentations passed to the handler in
             **Aspose.Slides.MailMerge.IMailMergeProcessor.MergeToMultiplePresentations(Aspose.Slides.IPresentation,Aspose.Slides.MailMerge.IMailMergeDataSource,Aspose.Slides.MailMerg**.


Use this type to build the data in code. To merge data from a CSV, XLSX, JSON or XML file,
             pass the file path or a stream to **IMailMergeProcessor** instead.


### See Also
* module [`aspose.slides.mail_merge`](/slides/python-net/aspose.slides.mail_merge)
* library [`Aspose.Slides`](/slides/python-net)

