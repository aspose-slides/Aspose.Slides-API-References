---
title: MailMergeDataSet
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/mailmergedataset/
---

## MailMergeDataSet class

  Represents a single data set of a mail merge: a collection of named text values that fill
  the placeholders of one copy of the template. Depending on the merge mode, one data set
  produces either a separate presentation or a group of slides in a single presentation.
  
  A placeholder in the template is written as the field name in double curly braces,
  for example {{title}}. Field names are case-insensitive: the placeholders
  {{title}} and {{Title}} are filled with the value of the same field.
  A placeholder whose field is not present in the data set is left unchanged.
  A field with an empty value replaces its placeholder with an empty string.
  Instances are created by  IMailMergeDataSource#addDataSet.
  
### MailMergeDataSet {#MailMergeDataSet}

| Name | Description |
| --- | --- |
| MailMergeDataSet() |  |

 **Returns:**
MailMergeDataSet


---


### addText {#addText}

| Name | Description |
| --- | --- |
| addText (String, String) | Adds a text field to the data set. The value replaces every placeholder {{fieldName}} on the slides and in the speaker notes of the template. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| fieldName | String | The name of the field, as written in the template placeholder without the curly braces. The name is case-insensitive. |
| text | String | The text that replaces the placeholder. An empty string removes the placeholder from the text. The text is inserted with the formatting of the first character of the placeholder. |

 **Returns:**
void

 **Exception**

| Error | Condition |
| --- | --- |
 | ArgumentException | fieldName is null, empty or consists only of white-space characters, or a field with the same name, compared case-insensitively, is already added to the data set. |


---


### getText {#getText}

| Name | Description |
| --- | --- |
| getText (String) | Gets the value of a text field of the data set. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| fieldName | String | The name of the field. The name is case-insensitive. |

 **Returns:**
String


---


