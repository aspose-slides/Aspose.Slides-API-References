---
title: merge_to_single_presentation method
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.mail_merge/mailmergeprocessor/merge_to_single_presentation/
weight: 20
---


## merge_to_single_presentation(self, template, source) {#ipresentation-imailmergedatasource}
Creates a single presentation in which the slides of the template are repeated for every data set
             of the data source and filled with its data.

### Returns

A new presentation that contains the template slides once for every data set, in the order
             of the data sets. The caller owns the presentation and must dispose it.



```python
def merge_to_single_presentation(self, template, source):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| template | [`IPresentation`](/slides/python-net/aspose.slides/ipresentation) | The template presentation. It is not modified. |
| source | [`IMailMergeDataSource`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource) | The data to fill the template with. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | `template` or `source` is None. |
| **RuntimeError(Proxy error(ArgumentException))** | `template` contains no slides, or<br/>             `source` contains no data sets. |


## merge_to_single_presentation(self, template, data) {#ipresentation-iorawiobase}
Reads the data from a stream and creates a single presentation in which the slides of the template
            are repeated for every data set and filled with its data. The supported data formats are described
            in [`IMailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor).

### Returns

A new presentation that contains the template slides once for every data set, in the order
            of the data sets. The caller owns the presentation and must dispose it.



```python
def merge_to_single_presentation(self, template, data):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| template | [`IPresentation`](/slides/python-net/aspose.slides/ipresentation) | The template presentation. It is not modified. |
| data | **io.RawIOBase** | The stream with CSV, XLSX, JSON or XML data. The data is read from the current<br/><br/>            position. Streams that do not support seeking are supported. The stream is not closed. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | `template` or `data` is None. |
| **RuntimeError(Proxy error(ArgumentException))** | `data` does not support reading, or<br/>            `template` contains no slides. |
| **RuntimeError(Proxy error(NotSupportedException))** | The data format is not recognized. |
| **RuntimeError(Proxy error(InvalidDataException))** | The data does not follow the format. |


## merge_to_single_presentation(self, template, data_path) {#ipresentation-str}
Reads the data from a file and creates a single presentation in which the slides of the template
            are repeated for every data set and filled with its data. The supported data formats are described
            in [`IMailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor).

### Returns

A new presentation that contains the template slides once for every data set, in the order
            of the data sets. The caller owns the presentation and must dispose it.



```python
def merge_to_single_presentation(self, template, data_path):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| template | [`IPresentation`](/slides/python-net/aspose.slides/ipresentation) | The template presentation. It is not modified. |
| data_path | **str** | The path to a CSV, XLSX, JSON or XML file. The format is detected by the file<br/><br/>            content, not by the extension. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | `template` is None. |
| **RuntimeError(Proxy error(ArgumentException))** | `data_path` is None or empty, or<br/>            `template` contains no slides. |
| **RuntimeError(Proxy error(FileNotFoundException))** | The file specified by `data_path` does not exist. |
| **RuntimeError(Proxy error(NotSupportedException))** | The data format is not recognized. |
| **RuntimeError(Proxy error(InvalidDataException))** | The data does not follow the format. |



### See Also
* class [`IMailMergeDataSource`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource)
* class [`IMailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor)
* class [`IPresentation`](/slides/python-net/aspose.slides/ipresentation)
* class [`MailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/mailmergeprocessor)
* module [`aspose.slides.mail_merge`](/slides/python-net/aspose.slides.mail_merge)
* library [`Aspose.Slides`](/slides/python-net)

