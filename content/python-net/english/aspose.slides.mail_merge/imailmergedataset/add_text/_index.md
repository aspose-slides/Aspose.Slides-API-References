---
title: add_text method
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.mail_merge/imailmergedataset/add_text/
weight: 10
---


## add_text(self, field_name, text) {#str-str}
Adds a text field to the data set. The value replaces every placeholder
             `{{fieldName}}` on the slides and in the speaker notes of the template.


```python
def add_text(self, field_name, text):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| field_name | **str** | The name of the field, as written in the template placeholder<br/><br/>             without the curly braces. The name is case-insensitive. |
| text | **str** | The text that replaces the placeholder. An empty string removes<br/><br/>             the placeholder from the text. The text is inserted with the formatting of the first<br/><br/>             character of the placeholder. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | `text` is None. |
| **RuntimeError(Proxy error(ArgumentException))** | `field_name` is None, empty or consists<br/>             only of white-space characters, or a field with the same name, compared case-insensitively,<br/>             is already added to the data set. |



### See Also
* class [`IMailMergeDataSet`](/slides/python-net/aspose.slides.mail_merge/imailmergedataset)
* module [`aspose.slides.mail_merge`](/slides/python-net/aspose.slides.mail_merge)
* library [`Aspose.Slides`](/slides/python-net)

