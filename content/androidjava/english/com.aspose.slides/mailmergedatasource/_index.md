---
title: MailMergeDataSource
second_title: Aspose.Slides for Android via Java API Reference
description: Represents the data of a mail merge an ordered collection of data sets each of which fills one copy  of the template.
type: docs
url: /com.aspose.slides/mailmergedatasource/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.slides.IMailMergeDataSource](../../com.aspose.slides/imailmergedatasource)
```
public final class MailMergeDataSource implements IMailMergeDataSource
```

Represents the data of a mail merge: an ordered collection of data sets, each of which fills one copy of the template.

--------------------

The order of the data sets defines the order of the result: the order of the slide groups in [IMailMergeProcessor.mergeToSinglePresentation(IPresentation,IMailMergeDataSource)](../../com.aspose.slides/imailmergeprocessor\#mergeToSinglePresentation-IPresentation-IMailMergeDataSource-) and the order of the presentations passed to the handler in [IMailMergeProcessor.mergeToMultiplePresentations(IPresentation,IMailMergeDataSource,MailMergedPresentationHandler)](../../com.aspose.slides/imailmergeprocessor\#mergeToMultiplePresentations-IPresentation-IMailMergeDataSource-MailMergedPresentationHandler-).

Use this type to build the data in code. To merge data from a CSV, XLSX, JSON or XML file, pass the file path or a stream to [IMailMergeProcessor](../../com.aspose.slides/imailmergeprocessor) instead.

--------------------

> ```
> String[] titles = { "Laptop X1", "Tablet S2", "Phone P3" };
>  MailMergeDataSource source = new MailMergeDataSource();
>  for (int i = 0; i < titles.length; i++)
>  source.addDataSet().addText("title", titles[i]);
>  MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      IPresentation result = mailMerge.mergeToSinglePresentation(template, source);
>      try {
>          result.save("catalog.pptx", SaveFormat.Pptx);
>      } finally {
>          result.dispose();
>      }
>  }finally {
>      template.dispose();
>  }
> ```
## Constructors

| Constructor | Description |
| --- | --- |
| [MailMergeDataSource()](#MailMergeDataSource--) | Initializes a new empty instance of the [MailMergeDataSource](../../com.aspose.slides/mailmergedatasource) class. |
## Methods

| Method | Description |
| --- | --- |
| [getCount()](#getCount--) | Gets the number of data sets in the data source. |
| [get_Item(int index)](#get-Item-int-) | Gets the data set at the specified index. |
| [addDataSet()](#addDataSet--) | Creates a new empty data set and adds it to the end of the data source. |
### MailMergeDataSource() {#MailMergeDataSource--}
```
public MailMergeDataSource()
```


Initializes a new empty instance of the [MailMergeDataSource](../../com.aspose.slides/mailmergedatasource) class. Use \#addDataSet.addDataSet to add data sets.

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  source.addDataSet().addText("title", "Laptop X1");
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

### getCount() {#getCount--}
```
public final int getCount()
```


Gets the number of data sets in the data source.

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  source.addDataSet().addText("title", "Laptop X1");
>  source.addDataSet().addText("title", "Tablet S2");
>  System.out.println("Presentations to create: " + source.getCount());
>  MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, source, (presentation, args) ->
>      {
>          presentation.save("product_" + (args.getIndex() + 1) + ".pptx", SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Returns:**
int
### get_Item(int index) {#get-Item-int-}
```
public final IMailMergeDataSet get_Item(int index)
```


Gets the data set at the specified index.

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  source.addDataSet().addText("title", "Laptop X1");
>  source.addDataSet().addText("title", "Tablet S2");
>  for (int i = 0; i < source.getCount(); i++)
>      System.out.println(source[i].GetText("title"));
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

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the data set. Value: The data set at the specified index. |

**Returns:**
[IMailMergeDataSet](../../com.aspose.slides/imailmergedataset)
### addDataSet() {#addDataSet--}
```
public final IMailMergeDataSet addDataSet()
```


Creates a new empty data set and adds it to the end of the data source.

**Returns:**
[IMailMergeDataSet](../../com.aspose.slides/imailmergedataset) - The created data set. Use it to add the field values.

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  IMailMergeDataSet laptop = source.addDataSet();
>  laptop.addText("title", "Laptop X1");
>  laptop.addText("price", "$999");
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
