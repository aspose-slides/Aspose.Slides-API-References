---
title: MailMergedPresentationArgs
second_title: Aspose.Slides for Android via Java API Reference
description: Provides information about a presentation created by  and passed to .
type: docs
url: /com.aspose.slides/mailmergedpresentationargs/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.slides.IMailMergedPresentationArgs](../../com.aspose.slides/imailmergedpresentationargs)
```
public final class MailMergedPresentationArgs implements IMailMergedPresentationArgs
```

Provides information about a presentation created by [IMailMergeProcessor.mergeToMultiplePresentations(IPresentation,IMailMergeDataSource,MailMergedPresentationHandler)](../../com.aspose.slides/imailmergeprocessor\#mergeToMultiplePresentations-IPresentation-IMailMergeDataSource-MailMergedPresentationHandler-) and passed to [MailMergedPresentationHandler](../../com.aspose.slides/mailmergedpresentationhandler).

--------------------

Use the arguments to tell the created presentations apart, for example to give each saved file a unique name based on its position or on its data.

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, "products.json", (presentation, args) ->
>      {
>          String fileName = (args.getIndex() + 1) + "_" + args.getDataSet().getText("title") + ".pptx";
>          presentation.save(fileName, SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```
## Methods

| Method | Description |
| --- | --- |
| [getIndex()](#getIndex--) | Gets the zero-based index of the data set that was used to create the presentation. |
| [getDataSet()](#getDataSet--) | Gets the data set that was used to fill the presentation. |
### getIndex() {#getIndex--}
```
public final int getIndex()
```


Gets the zero-based index of the data set that was used to create the presentation. The index matches the position of the data set in the data source and the order in which the presentations are created.

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, "products.csv", (presentation, args) ->
>      {
>          presentation.save("product_" + (args.getIndex() + 1) + ".pptx", SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Returns:**
int
### getDataSet() {#getDataSet--}
```
public final IMailMergeDataSet getDataSet()
```


Gets the data set that was used to fill the presentation.

--------------------

The presentation is already filled when the handler is called, so changes made to the data set at this point do not affect it. When the data is read from a file or a stream, the data set contains the values parsed from it.

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, "products.xlsx", (presentation, args) ->
>      {
>          String title = args.getDataSet().getText("title");
>          String fileName = title != null ? title : "product_" + (args.getIndex() + 1);
>          presentation.save(fileName + ".pptx", SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Returns:**
[IMailMergeDataSet](../../com.aspose.slides/imailmergedataset)
