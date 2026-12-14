---
title: MailMergeDataSet
second_title: Aspose.Slides for Android via Java API Reference
description: Represents a single data set of a mail merge a collection of named text values that fill  the placeholders of one copy of the template.
type: docs
url: /com.aspose.slides/mailmergedataset/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.slides.IMailMergeDataSet](../../com.aspose.slides/imailmergedataset)
```
public class MailMergeDataSet implements IMailMergeDataSet
```

Represents a single data set of a mail merge: a collection of named text values that fill the placeholders of one copy of the template. Depending on the merge mode, one data set produces either a separate presentation or a group of slides in a single presentation.

--------------------

A placeholder in the template is written as the field name in double curly braces, for example \{\{title\}\}. Field names are case-insensitive: the placeholders \{\{title\}\} and \{\{Title\}\} are filled with the value of the same field.

A placeholder whose field is not present in the data set is left unchanged. A field with an empty value replaces its placeholder with an empty string.

Instances are created by [IMailMergeDataSource.addDataSet](../../com.aspose.slides/imailmergedatasource\#addDataSet).

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  IMailMergeDataSet laptop = source.addDataSet();
>  laptop.addText("title", "Laptop X1");
>  laptop.addText("price", "$999");
>  IMailMergeDataSet tablet = source.addDataSet();
>  tablet.addText("title", "Tablet S2");
>  tablet.addText("price", "$499");
>  MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      IPresentation result = mailMerge.mergeToSinglePresentation(template, source);
>      try {
>          result.save("catalog.pptx", SaveFormat.Pptx);
>      } finally {
>          result.dispose();
>      }
>  } finally {
>      template.dispose();
>  }
> ```
## Constructors

| Constructor | Description |
| --- | --- |
| [MailMergeDataSet()](#MailMergeDataSet--) |  |
## Methods

| Method | Description |
| --- | --- |
| [addText(String fieldName, String text)](#addText-java.lang.String-java.lang.String-) | Adds a text field to the data set. |
| [getText(String fieldName)](#getText-java.lang.String-) | Gets the value of a text field of the data set. |
### MailMergeDataSet() {#MailMergeDataSet--}
```
public MailMergeDataSet()
```


### addText(String fieldName, String text) {#addText-java.lang.String-java.lang.String-}
```
public final void addText(String fieldName, String text)
```


Adds a text field to the data set. The value replaces every placeholder \{\{fieldName\}\} on the slides and in the speaker notes of the template.

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  IMailMergeDataSet dataSet = source.addDataSet();
>  dataSet.addText("title", "Laptop X1");
>  dataSet.addText("subtitle", "");
>  MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      IPresentation result = mailMerge.mergeToSinglePresentation(template, source);
>      try {
>          result.save("laptop.pptx", SaveFormat.Pptx);
>      } finally {
>          result.dispose();
>      }
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | java.lang.String | The name of the field, as written in the template placeholder without the curly braces. The name is case-insensitive. |
| text | java.lang.String | The text that replaces the placeholder. An empty string removes the placeholder from the text. The text is inserted with the formatting of the first character of the placeholder. |

### getText(String fieldName) {#getText-java.lang.String-}
```
public final String getText(String fieldName)
```


Gets the value of a text field of the data set.

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, "products.json", (presentation, args) ->
>      {
>          String title = args.getDataSet().getText("title");
>          String fileName = title != null ? title : "product_" + (args.getIndex() + 1);
>          presentation.save(fileName + ".pptx", SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| fieldName | java.lang.String | The name of the field. The name is case-insensitive. |

**Returns:**
java.lang.String - The value of the field, or null if the data set has no text field with the specified name or fieldName is null.
