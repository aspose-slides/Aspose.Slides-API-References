---
title: MailMergeDataSet class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.mail_merge/mailmergedataset/
---


## MailMergeDataSet class

Represents a single data set of a mail merge: a collection of named text values that fill
             the placeholders of one copy of the template. Depending on the merge mode, one data set
             produces either a separate presentation or a group of slides in a single presentation.

The MailMergeDataSet type exposes the following members:

## Constructors

| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/slides/python-net/aspose.slides.mail_merge/mailmergedataset/__init__/#) |  |

## Methods

| Method | Description |
| :- | :- |
| [`add_text(self, field_name, text)`](/slides/python-net/aspose.slides.mail_merge/mailmergedataset/add_text/#str-str) | Adds a text field to the data set. The value replaces every placeholder<br/>             `{{fieldName}}` on the slides and in the speaker notes of the template. |
| [`get_text(self, field_name)`](/slides/python-net/aspose.slides.mail_merge/mailmergedataset/get_text/#str) | Gets the value of a text field of the data set. |


### Remarks

A placeholder in the template is written as the field name in double curly braces,
             for example `{{title}}`. Field names are case-insensitive: the placeholders
             `{{title}}` and `{{Title}}` are filled with the value of the same field.


A placeholder whose field is not present in the data set is left unchanged.
             A field with an empty value replaces its placeholder with an empty string.


Instances are created by [`IMailMergeDataSource.add_data_set`](/slides/python-net/aspose.slides.mail_merge/imailmergedatasource/add_data_set).


### See Also
* module [`aspose.slides.mail_merge`](/slides/python-net/aspose.slides.mail_merge)
* library [`Aspose.Slides`](/slides/python-net)

