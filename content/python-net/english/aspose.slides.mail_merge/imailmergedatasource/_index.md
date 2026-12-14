---
title: IMailMergeDataSource class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.mail_merge/imailmergedatasource/
---


## IMailMergeDataSource class

Represents the data of a mail merge: an ordered collection of data sets, each of which fills one copy
             of the template.

The IMailMergeDataSource type exposes the following members:

## Properties

| Property | Description |
| :- | :- |
| [`count`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource/count/) | Gets the number of data sets in the data source. |

Gets the data set at the specified index.

## Indexer

| Name | Description |
| :- | :- |
| [`[index]`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource/__getitem__/) | The zero-based index of the data set. |

## Methods

| Method | Description |
| :- | :- |
| [`add_data_set(self)`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource/add_data_set/#) | Creates a new empty data set and adds it to the end of the data source. |


### Remarks

The order of the data sets defines the order of the result: the order of the slide
             groups in [`IMailMergeProcessor.merge_to_single_presentation`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor/merge_to_single_presentation/#ipresentation-imailmergedatasource)
             and the order of the presentations passed to the handler in
             **IMailMergeProcessor.merge_to_multiple_presentations**.


Use this type to build the data in code. To merge data from a CSV, XLSX, JSON or XML file,
             pass the file path or a stream to [`IMailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor) instead.


### See Also
* class [`IMailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor)
* module [`aspose.slides.mail_merge`](/slides/python-net/aspose.slides.mail_merge)
* library [`Aspose.Slides`](/slides/python-net)

