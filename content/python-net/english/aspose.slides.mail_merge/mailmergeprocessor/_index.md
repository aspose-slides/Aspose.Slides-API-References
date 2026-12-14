---
title: MailMergeProcessor class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.mail_merge/mailmergeprocessor/
---


## MailMergeProcessor class

Performs a mail merge: fills the placeholders of a template presentation with data and creates
            either a single presentation with the template slides repeated for every data set, or a separate
            presentation for every data set.

The MailMergeProcessor type exposes the following members:

## Constructors

| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/slides/python-net/aspose.slides.mail_merge/mailmergeprocessor/__init__/#) | Initializes a new instance of the [`MailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/mailmergeprocessor) class. |

## Methods

| Method | Description |
| :- | :- |
| [`merge_to_single_presentation(self, template, source)`](/slides/python-net/aspose.slides.mail_merge/mailmergeprocessor/merge_to_single_presentation/#ipresentation-imailmergedatasource) | Creates a single presentation in which the slides of the template are repeated for every data set<br/>             of the data source and filled with its data. |
| [`merge_to_single_presentation(self, template, data)`](/slides/python-net/aspose.slides.mail_merge/mailmergeprocessor/merge_to_single_presentation/#ipresentation-iorawiobase) | Reads the data from a stream and creates a single presentation in which the slides of the template<br/>            are repeated for every data set and filled with its data. The supported data formats are described<br/>            in [`IMailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor). |
| [`merge_to_single_presentation(self, template, data_path)`](/slides/python-net/aspose.slides.mail_merge/mailmergeprocessor/merge_to_single_presentation/#ipresentation-str) | Reads the data from a file and creates a single presentation in which the slides of the template<br/>            are repeated for every data set and filled with its data. The supported data formats are described<br/>            in [`IMailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/imailmergeprocessor). |


### Remarks

**Placeholders.** A placeholder is a field name in double curly braces, for example
            `{{title}}`, placed in the text of the template. Placeholders are replaced on the slides,
            including grouped shapes and table cells, and in the speaker notes. Placeholders on layout and
            master slides are not replaced. Field names are case-insensitive. A placeholder whose field is
            not present in the data set is left unchanged. The inserted value takes the formatting of the first
            character of the placeholder. Values must not contain placeholder text: such a value may be
            replaced again with the value of another field.


**Template.** The template is not modified. It must contain at least one slide.


**Data.** The data is either built in code with [`IMailMergeDataSource`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource) or read
            from a CSV, XLSX, JSON or XML file or stream. The format is detected by the content, not by the file
            extension. Data that is not recognized as any of these formats causes
            **System.NotSupportedException**. Data that is recognized but does not follow the format
            described below causes **System.IO.InvalidDataException**; its message contains the location of
            the error in the data. Every format must contain at least one data set.


**JSON.** The root object contains the `sets` array. Every set contains the
            `fields` array; every field contains the `name` and the `value` string.
            The optional `version` must be `"1.0"`. The optional field `type` must be
            `"text"`. Property names are case-sensitive; unknown properties are ignored. The data is read
            as UTF-8, or as UTF-16 when the data starts with a byte order mark.


**XML.** The root element `template` contains the `sets` element. Every
            `set` element contains `field` elements; every field contains the `name` and the
            `value` elements. An empty `value` element is an empty string. Element names are
            case-sensitive; unknown elements and comments are ignored. The encoding is taken from the XML
            declaration. Document type definitions (DTD) are not allowed.


**CSV.** Values are separated by a semicolon. The first row contains the field names and
            ends at the first empty name. Every following row is a data set; the data ends at the first empty
            row. Missing values at the end of a row are empty strings; values beyond the field names are
            ignored. A value that contains a semicolon, a quotation mark or a line break must be enclosed in
            quotation marks, and a quotation mark inside it is doubled. The data is read as UTF-8, or as UTF-16
            when the data starts with a byte order mark.


**XLSX.** The data is read from the first worksheet with the same rules as CSV: the first
            row contains the field names and ends at the first empty cell, every following row is a data set,
            and the data ends at the first empty row. An empty cell is an empty string. Numbers are converted
            to text with the invariant culture.


### See Also
* class [`IMailMergeDataSource`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource)
* class [`MailMergeProcessor`](/slides/python-net/aspose.slides.mail_merge/mailmergeprocessor)
* module [`aspose.slides.mail_merge`](/slides/python-net/aspose.slides.mail_merge)
* library [`Aspose.Slides`](/slides/python-net)

